```julia
using CImGui
using .CImGui: GLFWBackend, OpenGLBackend
using .GLFWBackend: GLFW
using .OpenGLBackend: ModernGL
using Colors: RGBA
using Base: @kwdef

@kwdef mutable struct InputText
    label::String = ""
    buf::String = ""
    buf_size::Int = 32
end

@kwdef mutable struct Button
    title = "Button"
    callback = nothing
end

macro cstatic_var(exprs...)
    global_sym = gensym(:cstatic_var)
    expr = exprs[1]
    epilogue = exprs[end]
    l, r = expr.args
    insert!(epilogue.args, 1, quote
        global $global_sym
        $l = $global_sym
    end)
    push!(epilogue.args, :($global_sym = $l))
    quote
        global $global_sym = $(esc(r))
        $(esc(epilogue))
    end
end

# CImGui.InputText
function imgui_control_item(ctx, item::InputText)
    null = '\0'
    nullpad_buf = rpad(item.buf, item.buf_size, null)
    value = @cstatic_var buf=nullpad_buf begin
        changed = CImGui.InputText(item.label, buf, item.buf_size)
    end
    if changed
        item.buf, = split(value, null)
    end
end

function imgui_control_item(ctx, item::Button)
    CImGui.Button(item.title) && item.callback !== nothing && @async item.callback()
end

error_callback(err::GLFW.GLFWError) = @error "GLFW ERROR: code $(err.code) msg: $(err.description)"

exit_on_esc() = true

function custom_key_callback(window::GLFW.Window, key, scancode, action, mods)
    exit_on_esc() && action == GLFW.PRESS && key == GLFW.KEY_ESCAPE && GLFW.SetWindowShouldClose(window, true)
    GLFWBackend.ImGui_ImplGlfw_KeyCallback(window, key, scancode, action, mods)
end

function runloop(window, ctx, glsl_version, push_window, app)
    GLFWBackend.ImGui_ImplGlfw_InitForOpenGL(window, true)
    OpenGLBackend.ImGui_ImplOpenGL3_Init(glsl_version)
    GLFW.SetKeyCallback(window, custom_key_callback)
    GLFW.SetErrorCallback(error_callback)
    try
        bgcolor = app.config.bgcolor
        quantum = 0.016666666f0
        while !GLFW.WindowShouldClose(window)
            yield()
            GLFW.WaitEvents(quantum)
            OpenGLBackend.ImGui_ImplOpenGL3_NewFrame()
            GLFWBackend.ImGui_ImplGlfw_NewFrame()
            CImGui.NewFrame()
            push_window(ctx, app)
            CImGui.Render()
            display_w, display_h = GLFW.GetFramebufferSize(window)
            ModernGL.glViewport(0, 0, display_w, display_h)
            ModernGL.glClearColor(bgcolor.r, bgcolor.g, bgcolor.b, bgcolor.alpha)
            ModernGL.glClear(ModernGL.GL_COLOR_BUFFER_BIT)
            OpenGLBackend.ImGui_ImplOpenGL3_RenderDrawData(CImGui.GetDrawData())
            GLFW.SwapBuffers(window)
        end
    catch e
        @error "Error in renderloop!" exception=e
        Base.show_backtrace(stderr, catch_backtrace())
    finally
        OpenGLBackend.ImGui_ImplOpenGL3_Shutdown()
        GLFWBackend.ImGui_ImplGlfw_Shutdown()
        CImGui.DestroyContext(ctx)
        GLFW.HideWindow(window)
        GLFW.DestroyWindow(window)
        notify(app.closenotify)
    end
end # function runloop()

function create_window(config, vsync=true)
    @static if Sys.isapple()
        # OpenGL 3.2 + GLSL 150
        glsl_version = 150
        GLFW.WindowHint(GLFW.CONTEXT_VERSION_MAJOR, 3)
        GLFW.WindowHint(GLFW.CONTEXT_VERSION_MINOR, 2)
        GLFW.WindowHint(GLFW.OPENGL_PROFILE, GLFW.OPENGL_CORE_PROFILE) # 3.2+ only
        GLFW.WindowHint(GLFW.OPENGL_FORWARD_COMPAT, ModernGL.GL_TRUE) # required on Mac
    else
        # OpenGL 3.0 + GLSL 130
        glsl_version = 130
        GLFW.WindowHint(GLFW.CONTEXT_VERSION_MAJOR, 3)
        GLFW.WindowHint(GLFW.CONTEXT_VERSION_MINOR, 0)
        # GLFW.WindowHint(GLFW.OPENGL_PROFILE, GLFW.OPENGL_CORE_PROFILE) # 3.2+ only
        # GLFW.WindowHint(GLFW.OPENGL_FORWARD_COMPAT, ModernGL.GL_TRUE) # 3.0+ only
    end
    window = GLFW.CreateWindow(config.width, config.height, config.title)
    GLFW.MakeContextCurrent(window)
    vsync && GLFW.SwapInterval(1)
    ctx = CImGui.CreateContext()
    (window, ctx, glsl_version)
end

@kwdef struct Window
    title = "Title"
    items = []
    show_window_closing_widget = true
    window_flags = CImGui.ImGuiWindowFlags(0)
end

custom_fonts(::Any) = nothing

function setup_window(ctx, window::Window)
    p_open = Ref(window.show_window_closing_widget)
    CImGui.Begin(window.title, p_open, window.window_flags) || (CImGui.End(); return)
    for item in window.items
        imgui_control_item(ctx, item)
    end
    CImGui.End()
end

struct App
    config::NamedTuple{(:width, :height, :title, :bgcolor)}
    windows::Vector{Window}
    closenotify::Condition
    function App(; config = (width = 800, height = 600, title = "App", bgcolor = RGBA(0.10, 0.18, 0.24)), windows::Vector{Window} = Window[], closenotify::Condition = Condition())
        app = new(config, windows, closenotify)
        window, ctx, glsl_version = create_window(app.config)
        custom_fonts(app)
        push_window(ctx, app) = setup_app(ctx, app)
        @async runloop(window, ctx, glsl_version, push_window, app)
        app
    end
end

function setup_app(ctx, app::App)
    for window in app.windows
        setup_window(ctx, window)
    end
end






function custom_fonts(app::App)
    fonts = CImGui.GetIO().Fonts
    glyph_ranges = CImGui.GetGlyphRangesKorean(fonts)
    CImGui.AddFontFromFileTTF(fonts, "IropkeBatangM.ttf", 20, C_NULL, glyph_ranges)
end

input1 = InputText(label="제목", buf="buf")
button1 = Button(title = "버튼", callback = () -> println("buf: ", input1.buf))
window1 = Window(items = [input1, button1])
app = App(windows = [window1])

Base.JLOptions().isinteractive==0 && wait(app.closenotify)
```
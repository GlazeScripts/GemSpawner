-- Visual Gem Counter (client-side display only)
-- Changes the number you SEE in your HUD. It does not change your real gems.
-- By GlazeOnTop

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local guiParent = (gethui and gethui()) or game:GetService("CoreGui")

local old = guiParent:FindFirstChild("GemCounterUI")
if old then old:Destroy() end

local conns = {}
local function track(c) conns[#conns + 1] = c return c end

-- Palette (all blue, no orange)
local C = {
    panel     = Color3.fromRGB(13, 20, 36),
    bar       = Color3.fromRGB(22, 34, 58),
    chip      = Color3.fromRGB(24, 46, 92),
    chipHover = Color3.fromRGB(34, 66, 128),
    slate     = Color3.fromRGB(38, 52, 82),
    slateHov  = Color3.fromRGB(52, 70, 108),
    blue      = Color3.fromRGB(64, 140, 255),
    blueLight = Color3.fromRGB(120, 185, 255),
    blueDark  = Color3.fromRGB(36, 98, 235),
    text      = Color3.fromRGB(235, 243, 255),
    title     = Color3.fromRGB(170, 205, 255),
    dim       = Color3.fromRGB(125, 145, 180),
    ok        = Color3.fromRGB(110, 225, 160),
    err       = Color3.fromRGB(255, 120, 120),
}

local function new(class, props, radius)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    if radius then
        local u = Instance.new("UICorner")
        if radius == "pill" then
            u.CornerRadius = UDim.new(0.5, 0)
        else
            u.CornerRadius = UDim.new(0, radius)
        end
        u.Parent = o
    end
    return o
end

local function outline(o, color, t, transparency)
    local s = Instance.new("UIStroke")
    s.Color, s.Thickness = color, t
    s.Transparency = transparency or 0
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = o
    return s
end

-- Hover + press feedback so buttons feel clickable
local function addFx(btn, baseColor, hoverColor, trigger)
    trigger = trigger or btn
    if btn:IsA("GuiButton") then btn.AutoButtonColor = false end
    local sc = Instance.new("UIScale")
    sc.Parent = btn
    local info = TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

    local function toScale(v)
        TweenService:Create(sc, info, { Scale = v }):Play()
    end
    local function toColor(c)
        if c then TweenService:Create(btn, info, { BackgroundColor3 = c }):Play() end
    end

    track(trigger.MouseEnter:Connect(function() toScale(1.04) toColor(hoverColor) end))
    track(trigger.MouseLeave:Connect(function() toScale(1) toColor(baseColor) end))
    track(trigger.MouseButton1Down:Connect(function() toScale(0.95) end))
    track(trigger.MouseButton1Up:Connect(function() toScale(1.04) end))
end

local function drag(handle, target)
    local down, start, origin
    track(handle.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            down, start, origin = true, i.Position, target.Position
            local c
            c = i.Changed:Connect(function()
                if i.UserInputState == Enum.UserInputState.End then
                    down = false
                    c:Disconnect()
                end
            end)
        end
    end))
    track(UIS.InputChanged:Connect(function(i)
        if down and (i.UserInputType == Enum.UserInputType.MouseMovement
            or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - start
            target.Position = UDim2.new(origin.X.Scale, origin.X.Offset + d.X,
                origin.Y.Scale, origin.Y.Offset + d.Y)
        end
    end))
end

-- UI ---------------------------------------------------------------
local FULL_H, MIN_H = 222, 54

local gui = Instance.new("ScreenGui")
gui.Name = "GemCounterUI"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = guiParent

local root = new("Frame", {
    Size = UDim2.fromOffset(290, FULL_H),
    Position = UDim2.new(0.5, -145, 0.4, 0),
    BackgroundColor3 = C.panel,
    BorderSizePixel = 0,
    Parent = gui,
}, 22)
outline(root, C.blue, 2)

-- Header pill (drag handle)
local header = new("Frame", {
    Size = UDim2.new(1, -20, 0, 34),
    Position = UDim2.fromOffset(10, 10),
    BackgroundColor3 = C.bar,
    BorderSizePixel = 0,
    Active = true,
    Parent = root,
}, "pill")

new("TextLabel", {
    Size = UDim2.new(1, -56, 1, 0),
    Position = UDim2.fromOffset(16, 0),
    BackgroundTransparency = 1,
    Text = "GEM SPAWNER ·  @GlazeOnTop",
    TextColor3 = C.title,
    TextXAlignment = Enum.TextXAlignment.Left,
    Font = Enum.Font.GothamBold,
    TextSize = 13,
    Parent = header,
})

local minBtn = new("TextButton", {
    Size = UDim2.fromOffset(24, 24),
    Position = UDim2.new(1, -30, 0, 5),
    BackgroundColor3 = C.blue,
    Text = "–",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamBold,
    TextSize = 16,
    Parent = header,
}, "pill")
addFx(minBtn, C.blue, C.blueLight)

local body = new("Frame", {
    Size = UDim2.new(1, 0, 1, -52),
    Position = UDim2.fromOffset(0, 52),
    BackgroundTransparency = 1,
    Parent = root,
})

local input = new("TextBox", {
    Size = UDim2.new(1, -28, 0, 38),
    Position = UDim2.fromOffset(14, 0),
    BackgroundColor3 = C.bar,
    PlaceholderText = "Amount to add",
    PlaceholderColor3 = C.dim,
    Text = "",
    TextColor3 = C.text,
    Font = Enum.Font.GothamMedium,
    TextSize = 14,
    ClearTextOnFocus = false,
    Parent = body,
}, "pill")
outline(input, C.blue, 1, 0.6)

-- Preset chips: 3 equal pills that fit inside the panel (14px margins, 8px gaps)
local presets = { 1000, 10000, 100000 }
local chipLabels = { "+1K", "+10K", "+100K" }
for i, amt in ipairs(presets) do
    local chip = new("TextButton", {
        Size = UDim2.fromOffset(82, 30),
        Position = UDim2.fromOffset(14 + (i - 1) * 90, 48),
        BackgroundColor3 = C.chip,
        Text = chipLabels[i],
        TextColor3 = C.blueLight,
        Font = Enum.Font.GothamBold,
        TextSize = 13,
        Parent = body,
    }, "pill")
    outline(chip, C.blue, 1.5)
    addFx(chip, C.chip, C.chipHover)
    track(chip.MouseButton1Click:Connect(function()
        input.Text = tostring(amt)
    end))
end

-- The gradient tints everything on the same object (including text), so the
-- gradient lives on a separate fill frame and the text sits on its own label.
local applyHolder = new("Frame", {
    Size = UDim2.fromOffset(154, 44),
    Position = UDim2.fromOffset(14, 88),
    BackgroundTransparency = 1,
    Parent = body,
})
local applyBtn = applyHolder -- visual holder; the click target is applyClick below

local applyFill = new("Frame", {
    Size = UDim2.fromScale(1, 1),
    BackgroundColor3 = Color3.fromRGB(255, 255, 255),
    BorderSizePixel = 0,
    ZIndex = 1,
    Parent = applyBtn,
}, "pill")
local grad = Instance.new("UIGradient")
grad.Color = ColorSequence.new(C.blueLight, C.blueDark)
grad.Rotation = 90
grad.Parent = applyFill

new("TextLabel", {
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    Text = "Apply",
    TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamBold,
    TextSize = 17,
    ZIndex = 2,
    Parent = applyHolder,
})

-- Transparent button on top: this is what receives taps
local applyClick = new("TextButton", {
    Size = UDim2.fromScale(1, 1),
    BackgroundTransparency = 1,
    Text = "",
    ZIndex = 3,
    Parent = applyHolder,
})
addFx(applyHolder, nil, nil, applyClick)

local resetBtn = new("TextButton", {
    Size = UDim2.fromOffset(100, 44),
    Position = UDim2.fromOffset(176, 88),
    BackgroundColor3 = C.slate,
    Text = "Reset",
    TextColor3 = C.text,
    Font = Enum.Font.GothamBold,
    TextSize = 16,
    Parent = body,
}, "pill")
outline(resetBtn, C.dim, 1.5, 0.4)
addFx(resetBtn, C.slate, C.slateHov)

local statusLbl = new("TextLabel", {
    Size = UDim2.new(1, -28, 0, 18),
    Position = UDim2.fromOffset(18, 142),
    BackgroundTransparency = 1,
    Text = "Idle",
    TextColor3 = C.dim,
    TextXAlignment = Enum.TextXAlignment.Left,
    Font = Enum.Font.Gotham,
    TextSize = 12,
    Parent = body,
})

local function setStatus(t, col)
    statusLbl.Text = t
    statusLbl.TextColor3 = col or C.dim
end

-- Minimize
local minimized = false
track(minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    body.Visible = not minimized
    TweenService:Create(root, TweenInfo.new(0.15), {
        Size = UDim2.fromOffset(290, minimized and MIN_H or FULL_H),
    }):Play()
    minBtn.Text = minimized and "+" or "–"
end))

drag(header, root)

-- Logic ------------------------------------------------------------
local PATH = { "RollBrawl", "HUD", "Gems", "BlueGems" }

local state = {
    label = nil, original = nil, commas = false,
    shown = nil, shownText = nil,
    run = 0, busy = false,
    textConn = nil, ancConn = nil,
}

local function findLabel()
    local node = playerGui
    for _, n in ipairs(PATH) do
        node = node and node:FindFirstChild(n)
    end
    if not node then return nil end
    if node:IsA("TextLabel") then return node end
    return node:FindFirstChildWhichIsA("TextLabel", true)
end

local function toNumber(s)
    local digits = s:gsub("[,%s]", "")
    if digits:match("^%d+$") and #digits <= 15 then
        return tonumber(digits)
    end
end

local function fmt(n)
    local s = string.format("%.0f", n)
    if state.commas then
        local out = s:reverse():gsub("(%d%d%d)", "%1,"):reverse()
        s = out:gsub("^,", "")
    end
    return s
end

local function unbind()
    if state.textConn then state.textConn:Disconnect() end
    if state.ancConn then state.ancConn:Disconnect() end
    state.textConn, state.ancConn, state.label = nil, nil, nil
end

local function bind(label)
    if state.label == label then return end
    unbind()
    state.label = label
    state.textConn = label:GetPropertyChangedSignal("Text"):Connect(function()
        if state.shownText and label.Text ~= state.shownText then
            label.Text = state.shownText
        end
    end)
    state.ancConn = label.AncestryChanged:Connect(function(_, parent)
        if not parent then unbind() end
    end)
end

local function show(n)
    state.shown = n
    state.shownText = fmt(n)
    if state.label then state.label.Text = state.shownText end
end

local function apply()
    if state.busy then return end

    local amount = toNumber(input.Text)
    if not amount or amount <= 0 then
        setStatus("Enter a valid number", C.err)
        return
    end

    local label = state.label or findLabel()
    if not label then
        setStatus("Gem label not found", C.err)
        return
    end

    local from = state.shown
    if not from then
        from = toNumber(label.Text)
        if not from then
            setStatus("Couldn't read current gems", C.err)
            return
        end
        state.original = label.Text
        state.commas = label.Text:find(",") ~= nil
    end

    bind(label)

    local to = from + amount
    local step = math.max(1, math.ceil(amount / 100))
    state.busy = true
    state.run += 1
    local mine = state.run
    setStatus("Counting...", C.dim)

    task.spawn(function()
        local n = from
        while n < to and mine == state.run and gui.Parent do
            n = math.min(n + step, to)
            show(n)
            task.wait(0.03)
        end
        if mine == state.run then
            state.busy = false
            setStatus("Showing " .. tostring(state.shownText), C.ok)
        end
    end)
end

local function reset()
    state.run += 1
    state.busy = false
    if state.label and state.original then
        state.label.Text = state.original
    end
    state.shown, state.shownText, state.original = nil, nil, nil
    unbind()
    setStatus("Reset", C.dim)
end

track(applyClick.MouseButton1Click:Connect(apply))
track(resetBtn.MouseButton1Click:Connect(reset))

-- Re-bind if the game rebuilds its HUD
task.spawn(function()
    while gui.Parent do
        task.wait(1)
        if state.shownText and not state.label then
            local l = findLabel()
            if l then
                bind(l)
                l.Text = state.shownText
            end
        end
    end
end)

gui.Destroying:Connect(function()
    state.run += 1
    unbind()
    for _, c in ipairs(conns) do c:Disconnect() end
end)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Stats = game:GetService("Stats")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local SCRIPT_IMAGE_ID = "rbxassetid://73528479002511"
local ANIME_FRAME_IMAGE_ID = SCRIPT_IMAGE_ID

if CoreGui:FindFirstChild("BlackEyeGui") then
    CoreGui:FindFirstChild("BlackEyeGui"):Destroy()
elseif playerGui:FindFirstChild("BlackEyeGui") then
    playerGui:FindFirstChild("BlackEyeGui"):Destroy()
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BlackEyeGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

pcall(function() ScreenGui.Parent = CoreGui end)
if not ScreenGui.Parent then ScreenGui.Parent = playerGui end

-- ================= دعم جميع الأجهزة (مقياس تلقائي للشاشة) =================
local RootScale = Instance.new("UIScale")
RootScale.Name = "DeviceScale"
RootScale.Scale = 1
RootScale.Parent = ScreenGui

local function updateDeviceScale()
    local cam = Workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local minDim = math.min(vp.X, vp.Y)
    local scale = math.clamp(minDim / 420, 0.72, 1.35)
    if UserInputService.KeyboardEnabled and not UserInputService.TouchEnabled then
        scale = math.clamp(vp.Y / 720, 0.85, 1.25)
    end
    RootScale.Scale = scale
end
updateDeviceScale()

local function clampPositionToViewport(pos, sizePx)
    local cam = Workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(1280, 720)
    local s = RootScale.Scale > 0 and RootScale.Scale or 1
    local maxX = math.max(0, (vp.X / s) - sizePx.X)
    local maxY = math.max(0, (vp.Y / s) - sizePx.Y)
    local x = pos.X.Scale * (vp.X / s) + pos.X.Offset
    local y = pos.Y.Scale * (vp.Y / s) + pos.Y.Offset
    x = math.clamp(x, 6, math.max(6, maxX - 6))
    y = math.clamp(y, 6, math.max(6, maxY - 6))
    return UDim2.new(0, x, 0, y)
end

-- ================= أنظمة الألوان =================
local colorThemes = {
    {
        bg0 = Color3.fromRGB(10, 10, 10),
        bgMid = Color3.fromRGB(115, 115, 115),
        bg1 = Color3.fromRGB(18, 18, 18),
        stroke = Color3.fromRGB(255, 255, 255)
    },
    {
        bg0 = Color3.fromRGB(32, 32, 32),
        bgMid = Color3.fromRGB(175, 175, 175),
        bg1 = Color3.fromRGB(24, 24, 24),
        stroke = Color3.fromRGB(220, 220, 220)
    },
    {
        bg0 = Color3.fromRGB(0, 0, 0),
        bgMid = Color3.fromRGB(70, 70, 70),
        bg1 = Color3.fromRGB(255, 255, 255),
        stroke = Color3.fromRGB(255, 255, 255)
    }
}
local currentThemeIndex = 1
local trackedGradients = {}
local trackedStrokes = {}

local function getTheme()
    return colorThemes[currentThemeIndex]
end

local function applyBWGradient(parent, rotation)
    local t = getTheme()
    local grad = Instance.new("UIGradient")
    grad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, t.bg0),
        ColorSequenceKeypoint.new(0.5, t.bgMid),
        ColorSequenceKeypoint.new(1, t.bg1)
    })
    grad.Rotation = rotation or 15
    grad.Parent = parent
    table.insert(trackedGradients, grad)
    return grad
end

local function applyThemeToAll()
    local t = getTheme()
    for _, grad in ipairs(trackedGradients) do
        if grad and grad.Parent then
            grad.Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, t.bg0),
                ColorSequenceKeypoint.new(0.5, t.bgMid),
                ColorSequenceKeypoint.new(1, t.bg1)
            })
        end
    end
    for _, stroke in ipairs(trackedStrokes) do
        if stroke and stroke.Parent then
            stroke.Color = t.stroke
        end
    end
end

local function makeDraggable(target, handle, isLockedFn)
    handle = handle or target
    local dragging = false
    local dragInput, dragStart, startPos

    handle.InputBegan:Connect(function(input)
        if isLockedFn and isLockedFn() then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = target.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)

    handle.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and input == dragInput and not (isLockedFn and isLockedFn()) then
            local s = RootScale.Scale > 0 and RootScale.Scale or 1
            local delta = (input.Position - dragStart) / s
            local nextPos = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            target.Position = clampPositionToViewport(nextPos, target.AbsoluteSize / s)
        end
    end)
end

local isMenuPinned = false
local isIconPinned = false
local pinnedIconPos = nil
local leaveAlertsEnabled = false

-- ================= كاش صور اللاعبين =================
local headshotCache = {}
local function getHeadshotAsync(userId)
    if headshotCache[userId] then return headshotCache[userId] end
    local ok, thumb = pcall(function()
        return Players:GetUserThumbnailAsync(userId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size150x150)
    end)
    if ok and thumb and thumb ~= "" then
        headshotCache[userId] = thumb
        return thumb
    end
    return SCRIPT_IMAGE_ID
end

-- ================= شاشة البداية (3 ثوانٍ + صورة السكربت + عداد 1% إلى 100%) =================
local SplashFrame = Instance.new("Frame")
SplashFrame.Name = "BlackEyeSplash"
SplashFrame.Size = UDim2.new(2, 0, 2, 0)
SplashFrame.Position = UDim2.new(-0.5, 0, -0.5, 0)
SplashFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
SplashFrame.BorderSizePixel = 0
SplashFrame.ZIndex = 100
SplashFrame.Parent = ScreenGui

local AnimeStage = Instance.new("Frame")
AnimeStage.Size = UDim2.new(1, 0, 1, 0)
AnimeStage.BackgroundColor3 = Color3.fromRGB(5, 5, 5)
AnimeStage.BorderSizePixel = 0
AnimeStage.ClipsDescendants = true
AnimeStage.ZIndex = 101
AnimeStage.Parent = SplashFrame

local AnimeAuraRing = Instance.new("Frame")
AnimeAuraRing.Size = UDim2.new(0, 270, 0, 270)
AnimeAuraRing.Position = UDim2.new(0.5, 0, 0.44, 0)
AnimeAuraRing.AnchorPoint = Vector2.new(0.5, 0.5)
AnimeAuraRing.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
AnimeAuraRing.BorderSizePixel = 0
AnimeAuraRing.ZIndex = 102
AnimeAuraRing.Parent = AnimeStage
Instance.new("UICorner", AnimeAuraRing).CornerRadius = UDim.new(1, 0)

local AnimeAuraGrad = Instance.new("UIGradient")
AnimeAuraGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 0, 0)),
    ColorSequenceKeypoint.new(0.3, Color3.fromRGB(255, 255, 255)),
    ColorSequenceKeypoint.new(0.6, Color3.fromRGB(45, 45, 45)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 255, 255))
})
AnimeAuraGrad.Parent = AnimeAuraRing

local AnimeAvatar = Instance.new("ImageLabel")
AnimeAvatar.Size = UDim2.new(0, 240, 0, 240)
AnimeAvatar.Position = UDim2.new(0.5, 0, 0.44, 0)
AnimeAvatar.AnchorPoint = Vector2.new(0.5, 0.5)
AnimeAvatar.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
AnimeAvatar.BorderSizePixel = 0
AnimeAvatar.Image = ANIME_FRAME_IMAGE_ID
AnimeAvatar.ScaleType = Enum.ScaleType.Crop
AnimeAvatar.ZIndex = 103
AnimeAvatar.Parent = AnimeStage
Instance.new("UICorner", AnimeAvatar).CornerRadius = UDim.new(1, 0)

local AnimeStroke = Instance.new("UIStroke")
AnimeStroke.Thickness = 3
AnimeStroke.Color = Color3.fromRGB(255, 255, 255)
AnimeStroke.Parent = AnimeAvatar

local speedLines = {}
for i = 1, 14 do
    local line = Instance.new("Frame")
    line.Size = UDim2.new(0, math.random(50, 140), 0, 2)
    line.Position = UDim2.new(math.random(), 0, math.random(), 0)
    line.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    line.BackgroundTransparency = math.random(25, 75) / 100
    line.BorderSizePixel = 0
    line.ZIndex = 102
    line.Parent = AnimeStage
    table.insert(speedLines, line)
end

local AnimeTagLabel = Instance.new("TextLabel")
AnimeTagLabel.Size = UDim2.new(0.8, 0, 0, 24)
AnimeTagLabel.Position = UDim2.new(0.5, 0, 0.66, 0)
AnimeTagLabel.AnchorPoint = Vector2.new(0.5, 0.5)
AnimeTagLabel.BackgroundTransparency = 1
AnimeTagLabel.Text = "ANIME CORE • BLACK EYE"
AnimeTagLabel.TextColor3 = Color3.fromRGB(220, 220, 220)
AnimeTagLabel.TextSize = 12
AnimeTagLabel.Font = Enum.Font.GothamBold
AnimeTagLabel.ZIndex = 104
AnimeTagLabel.Parent = SplashFrame

local LoadingPercentLabel = Instance.new("TextLabel")
LoadingPercentLabel.Size = UDim2.new(0.62, 0, 0, 26)
LoadingPercentLabel.Position = UDim2.new(0.5, 0, 0.72, 0)
LoadingPercentLabel.AnchorPoint = Vector2.new(0.5, 1)
LoadingPercentLabel.BackgroundTransparency = 1
LoadingPercentLabel.Text = "1%"
LoadingPercentLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
LoadingPercentLabel.TextSize = 18
LoadingPercentLabel.Font = Enum.Font.GothamBlack
LoadingPercentLabel.ZIndex = 105
LoadingPercentLabel.Parent = SplashFrame

local SplashBarBg = Instance.new("Frame")
SplashBarBg.Size = UDim2.new(0.62, 0, 0, 14)
SplashBarBg.Position = UDim2.new(0.5, 0, 0.74, 0)
SplashBarBg.AnchorPoint = Vector2.new(0.5, 0.5)
SplashBarBg.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
SplashBarBg.BorderSizePixel = 0
SplashBarBg.ZIndex = 104
SplashBarBg.Parent = SplashFrame
Instance.new("UICorner", SplashBarBg).CornerRadius = UDim.new(1, 0)

local SplashBarStroke = Instance.new("UIStroke")
SplashBarStroke.Thickness = 1.4
SplashBarStroke.Color = Color3.fromRGB(255, 255, 255)
SplashBarStroke.Parent = SplashBarBg

local SplashBarFill = Instance.new("Frame")
SplashBarFill.Size = UDim2.new(0.01, 0, 1, 0)
SplashBarFill.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
SplashBarFill.BorderSizePixel = 0
SplashBarFill.ZIndex = 105
SplashBarFill.Parent = SplashBarBg
Instance.new("UICorner", SplashBarFill).CornerRadius = UDim.new(1, 0)
applyBWGradient(SplashBarFill, 0)

local SplashWelcomeLabel = Instance.new("TextLabel")
SplashWelcomeLabel.Size = UDim2.new(0.95, 0, 0, 56)
SplashWelcomeLabel.Position = UDim2.new(0.5, 0, 0.5, 0)
SplashWelcomeLabel.AnchorPoint = Vector2.new(0.5, 0.5)
SplashWelcomeLabel.BackgroundTransparency = 1
SplashWelcomeLabel.Text = "⚜️نورت/ي السكربت⚜️"
SplashWelcomeLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
SplashWelcomeLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
SplashWelcomeLabel.TextStrokeTransparency = 0
SplashWelcomeLabel.TextSize = 26
SplashWelcomeLabel.Font = Enum.Font.GothamBlack
SplashWelcomeLabel.TextTransparency = 1
SplashWelcomeLabel.ZIndex = 106
SplashWelcomeLabel.Parent = SplashFrame

-- ================= فحص الاستراحة / نهاية الجيم للإشعارات =================
local function isRoundEndOrIntermission()
    local containers = { playerGui }
    pcall(function() table.insert(containers, CoreGui) end)
    for _, root in ipairs(containers) do
        for _, obj in ipairs(root:GetDescendants()) do
            if (obj:IsA("TextLabel") or obj:IsA("TextButton")) and not obj:IsDescendantOf(ScreenGui) and obj.Visible then
                local txt = tostring(obj.Text or "")
                if string.find(txt, "استراحة", 1, true)
                    or string.find(txt, "إعادة التصويت", 1, true)
                    or string.find(string.lower(txt), "intermission", 1, true)
                    or string.find(string.lower(txt), "voting", 1, true) then
                    return true
                end
            end
        end
    end
    return false
end

-- ================= إشعارات أعلى اليمين (طاح / انقذ) =================
local NotifyHolder = Instance.new("Frame")
NotifyHolder.Name = "NotifyHolder"
NotifyHolder.Size = UDim2.new(0, 340, 0, 260)
NotifyHolder.Position = UDim2.new(1, -12, 0, 12)
NotifyHolder.AnchorPoint = Vector2.new(1, 0)
NotifyHolder.BackgroundTransparency = 1
NotifyHolder.ZIndex = 30
NotifyHolder.Parent = ScreenGui

local NotifyLayout = Instance.new("UIListLayout")
NotifyLayout.FillDirection = Enum.FillDirection.Vertical
NotifyLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right
NotifyLayout.VerticalAlignment = Enum.VerticalAlignment.Top
NotifyLayout.Padding = UDim.new(0, 6)
NotifyLayout.Parent = NotifyHolder

local function createMiniPlayerBox(parent, plr, width)
    local box = Instance.new("Frame")
    box.Size = UDim2.new(0, width, 1, 0)
    box.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    box.BackgroundTransparency = 0.22
    box.BorderSizePixel = 0
    box.ZIndex = 32
    box.Parent = parent

    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 7)
    applyBWGradient(box, 15)

    local s = Instance.new("UIStroke")
    s.Thickness = 1
    s.Color = Color3.fromRGB(255, 255, 255)
    s.Parent = box
    table.insert(trackedStrokes, s)

    local img = Instance.new("ImageLabel")
    img.Size = UDim2.new(0, 28, 0, 28)
    img.Position = UDim2.new(0, 5, 0.5, 0)
    img.AnchorPoint = Vector2.new(0, 0.5)
    img.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    img.BorderSizePixel = 0
    img.ZIndex = 33
    img.Parent = box
    Instance.new("UICorner", img).CornerRadius = UDim.new(0, 5)

    task.spawn(function()
        if plr and img.Parent then img.Image = getHeadshotAsync(plr.UserId) end
    end)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -38, 1, 0)
    lbl.Position = UDim2.new(0, 36, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = plr and plr.Name or "?"
    lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    lbl.TextSize = 10
    lbl.Font = Enum.Font.GothamBold
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextTruncate = Enum.TextTruncate.AtEnd
    lbl.ZIndex = 33
    lbl.Parent = box
end

local recentAlertKeys = {}
local function pushAlert(mode, actorPlayer, targetPlayer)
    if not targetPlayer then return end
    if mode == "revive" then
        if not actorPlayer or actorPlayer == targetPlayer then return end
        if isRoundEndOrIntermission() then return end
    end

    local key = mode .. "_" .. tostring(targetPlayer.UserId) .. "_" .. tostring(actorPlayer and actorPlayer.UserId or 0)
    local now = os.clock()
    if recentAlertKeys[key] and (now - recentAlertKeys[key]) < 3.0 then return end
    recentAlertKeys[key] = now

    local row = Instance.new("Frame")
    row.Size = UDim2.new(0, 326, 0, 40)
    row.BackgroundTransparency = 1
    row.ZIndex = 31
    row.Parent = NotifyHolder

    local rowLayout = Instance.new("UIListLayout")
    rowLayout.FillDirection = Enum.FillDirection.Horizontal
    rowLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right
    rowLayout.VerticalAlignment = Enum.VerticalAlignment.Center
    rowLayout.Padding = UDim.new(0, 5)
    rowLayout.Parent = row

    if mode == "down" then
        local tag = Instance.new("TextLabel")
        tag.Size = UDim2.new(0, 42, 1, 0)
        tag.BackgroundTransparency = 1
        tag.Text = "طاح"
        tag.TextColor3 = Color3.fromRGB(255, 255, 255)
        tag.TextSize = 12
        tag.Font = Enum.Font.GothamBold
        tag.ZIndex = 32
        tag.Parent = row
        createMiniPlayerBox(row, targetPlayer, 148)
    else
        createMiniPlayerBox(row, actorPlayer, 118)
        local tag = Instance.new("TextLabel")
        tag.Size = UDim2.new(0, 38, 1, 0)
        tag.BackgroundTransparency = 1
        tag.Text = "انقذ"
        tag.TextColor3 = Color3.fromRGB(255, 255, 255)
        tag.TextSize = 12
        tag.Font = Enum.Font.GothamBold
        tag.ZIndex = 32
        tag.Parent = row
        createMiniPlayerBox(row, targetPlayer, 118)
    end

    task.delay(5, function()
        if row and row.Parent then row:Destroy() end
    end)
end

-- ================= إشعار مغادرة لاعب أعلى الشاشة =================
local LeaveBannerHolder = Instance.new("Frame")
LeaveBannerHolder.Name = "LeaveBannerHolder"
LeaveBannerHolder.Size = UDim2.new(0, 310, 0, 140)
LeaveBannerHolder.Position = UDim2.new(0.5, 0, 0, 8)
LeaveBannerHolder.AnchorPoint = Vector2.new(0.5, 0)
LeaveBannerHolder.BackgroundTransparency = 1
LeaveBannerHolder.ZIndex = 35
LeaveBannerHolder.Parent = ScreenGui

local LeaveLayout = Instance.new("UIListLayout")
LeaveLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
LeaveLayout.Padding = UDim.new(0, 5)
LeaveLayout.Parent = LeaveBannerHolder

local function pushLeaveBanner(plr)
    if not leaveAlertsEnabled or not plr then return end

    local card = Instance.new("Frame")
    card.Size = UDim2.new(0, 295, 0, 44)
    card.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    card.BackgroundTransparency = 0.2
    card.BorderSizePixel = 0
    card.ZIndex = 36
    card.Parent = LeaveBannerHolder

    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 8)
    applyBWGradient(card, 15)

    local s = Instance.new("UIStroke")
    s.Thickness = 1.1
    s.Color = Color3.fromRGB(255, 255, 255)
    s.Parent = card
    table.insert(trackedStrokes, s)

    local img = Instance.new("ImageLabel")
    img.Size = UDim2.new(0, 32, 0, 32)
    img.Position = UDim2.new(0, 6, 0.5, 0)
    img.AnchorPoint = Vector2.new(0, 0.5)
    img.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    img.BorderSizePixel = 0
    img.ZIndex = 37
    img.Parent = card
    Instance.new("UICorner", img).CornerRadius = UDim.new(0, 6)

    task.spawn(function()
        if img.Parent then img.Image = getHeadshotAsync(plr.UserId) end
    end)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -46, 1, 0)
    lbl.Position = UDim2.new(0, 44, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = plr.DisplayName .. " (@" .. plr.Name .. ") غادر السيرفر"
    lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
    lbl.TextSize = 10
    lbl.Font = Enum.Font.GothamBold
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.TextTruncate = Enum.TextTruncate.AtEnd
    lbl.ZIndex = 37
    lbl.Parent = card

    task.delay(5, function()
        if card and card.Parent then card:Destroy() end
    end)
end

-- ================= 1. الأيقونة الدائرية العائمة (تثبيت حقيقي + سحب متعدد الأجهزة) =================
local IconContainer = Instance.new("Frame")
IconContainer.Name = "IconContainer"
IconContainer.Size = UDim2.new(0, 68, 0, 68)
IconContainer.Position = UDim2.new(0, 40, 0.3, 0)
IconContainer.BackgroundTransparency = 1
IconContainer.ZIndex = 20
IconContainer.Parent = ScreenGui

local RingFrame = Instance.new("Frame")
RingFrame.Size = UDim2.new(0, 64, 0, 64)
RingFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
RingFrame.AnchorPoint = Vector2.new(0.5, 0.5)
RingFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
RingFrame.BorderSizePixel = 0
RingFrame.ZIndex = 20
RingFrame.Parent = IconContainer
Instance.new("UICorner", RingFrame).CornerRadius = UDim.new(1, 0)

local RingGradient = Instance.new("UIGradient")
RingGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 0, 0)),
    ColorSequenceKeypoint.new(0.25, Color3.fromRGB(255, 255, 255)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 0, 0)),
    ColorSequenceKeypoint.new(0.75, Color3.fromRGB(255, 255, 255)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 0, 0))
})
RingGradient.Parent = RingFrame

local IconButton = Instance.new("ImageButton")
IconButton.Size = UDim2.new(0, 56, 0, 56)
IconButton.Position = UDim2.new(0.5, 0, 0.5, 0)
IconButton.AnchorPoint = Vector2.new(0.5, 0.5)
IconButton.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
IconButton.Image = SCRIPT_IMAGE_ID
IconButton.ScaleType = Enum.ScaleType.Crop
IconButton.BorderSizePixel = 0
IconButton.Active = true
IconButton.ZIndex = 22
IconButton.Parent = IconContainer
Instance.new("UICorner", IconButton).CornerRadius = UDim.new(1, 0)

local SkullsHolder = Instance.new("Frame")
SkullsHolder.Size = UDim2.new(1, 0, 1, 0)
SkullsHolder.Position = UDim2.new(0.5, 0, 0.5, 0)
SkullsHolder.AnchorPoint = Vector2.new(0.5, 0.5)
SkullsHolder.BackgroundTransparency = 1
SkullsHolder.Active = false
SkullsHolder.ZIndex = 23
SkullsHolder.Parent = IconContainer

for i = 1, 4 do
    local angle = (i - 1) * (math.pi * 2 / 4)
    local skull = Instance.new("TextLabel")
    skull.Size = UDim2.new(0, 14, 0, 14)
    skull.AnchorPoint = Vector2.new(0.5, 0.5)
    skull.Position = UDim2.new(0.5, math.cos(angle) * 32, 0.5, math.sin(angle) * 32)
    skull.BackgroundTransparency = 1
    skull.Text = "☠"
    skull.TextColor3 = Color3.fromRGB(255, 255, 255)
    skull.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    skull.TextStrokeTransparency = 0
    skull.TextSize = 13
    skull.Font = Enum.Font.GothamBold
    skull.ZIndex = 24
    skull.Parent = SkullsHolder
end

local IconDragOverlay = Instance.new("TextButton")
IconDragOverlay.Size = UDim2.new(1, 0, 1, 0)
IconDragOverlay.BackgroundTransparency = 1
IconDragOverlay.Text = ""
IconDragOverlay.Active = true
IconDragOverlay.ZIndex = 25
IconDragOverlay.Parent = IconContainer

local MainFrame, ContentArea, SelectPlayerGui, AdjustBoxGui
local clearContent

local function setMenuVisible(state)
    MainFrame.Visible = state
    if not state then
        ContentArea.Visible = false
        SelectPlayerGui.Visible = false
        AdjustBoxGui.Visible = false
        clearContent()
    end
end

local iconDragging, iconDragStart, iconStartPos, iconMoved = false, nil, nil, false
IconDragOverlay.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        iconDragging = true
        iconMoved = false
        iconDragStart = input.Position
        iconStartPos = pinnedIconPos or IconContainer.Position
    end
end)
IconDragOverlay.InputChanged:Connect(function(input)
    if iconDragging and not isIconPinned and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local s = RootScale.Scale > 0 and RootScale.Scale or 1
        local delta = (input.Position - iconDragStart) / s
        if delta.Magnitude > 5 then
            iconMoved = true
            local nextPos = UDim2.new(iconStartPos.X.Scale, iconStartPos.X.Offset + delta.X, iconStartPos.Y.Scale, iconStartPos.Y.Offset + delta.Y)
            IconContainer.Position = clampPositionToViewport(nextPos, Vector2.new(68, 68))
        end
    end
end)
IconDragOverlay.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        local wasMoved = iconMoved
        iconDragging = false
        if not wasMoved then
            setMenuVisible(not MainFrame.Visible)
        end
    end
end)

-- ================= 2. القائمة الرئيسية =================
MainFrame = Instance.new("Frame")
MainFrame.Name = "BlackEyeMenu"
MainFrame.Size = UDim2.new(0, 470, 0, 295)
MainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
MainFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.ZIndex = 10
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)
applyBWGradient(MainFrame, 45)

local MainStroke = Instance.new("UIStroke")
MainStroke.Thickness = 2
MainStroke.Color = Color3.fromRGB(255, 255, 255)
MainStroke.Parent = MainFrame
table.insert(trackedStrokes, MainStroke)

local DragBar = Instance.new("Frame")
DragBar.Size = UDim2.new(1, -200, 0, 50)
DragBar.Position = UDim2.new(0.5, 0, 0, 0)
DragBar.AnchorPoint = Vector2.new(0.5, 0)
DragBar.BackgroundTransparency = 1
DragBar.ZIndex = 12
DragBar.Parent = MainFrame
makeDraggable(MainFrame, DragBar, function() return isMenuPinned end)

local TimerLabel = Instance.new("TextLabel")
TimerLabel.Size = UDim2.new(0, 120, 0, 20)
TimerLabel.Position = UDim2.new(0.5, 0, 0, 8)
TimerLabel.AnchorPoint = Vector2.new(0.5, 0)
TimerLabel.BackgroundTransparency = 1
TimerLabel.Text = "00:00:00"
TimerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TimerLabel.TextSize = 13
TimerLabel.Font = Enum.Font.GothamBold
TimerLabel.ZIndex = 15
TimerLabel.Parent = MainFrame

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(0, 120, 0, 18)
TitleLabel.Position = UDim2.new(0.5, 0, 0, 26)
TitleLabel.AnchorPoint = Vector2.new(0.5, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "Black Eye"
TitleLabel.TextColor3 = Color3.fromRGB(220, 220, 220)
TitleLabel.TextSize = 11
TitleLabel.Font = Enum.Font.GothamSemibold
TitleLabel.ZIndex = 15
TitleLabel.Parent = MainFrame

local PinIconButton = Instance.new("TextButton")
PinIconButton.Size = UDim2.new(0, 72, 0, 26)
PinIconButton.Position = UDim2.new(1, -108, 0, 10)
PinIconButton.AnchorPoint = Vector2.new(1, 0)
PinIconButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
PinIconButton.BorderSizePixel = 0
PinIconButton.Text = "تثبيت الصوره"
PinIconButton.TextColor3 = Color3.fromRGB(255, 255, 255)
PinIconButton.TextSize = 10
PinIconButton.Font = Enum.Font.GothamBold
PinIconButton.ZIndex = 18
PinIconButton.Parent = MainFrame
Instance.new("UICorner", PinIconButton).CornerRadius = UDim.new(0, 6)

local PinButton = Instance.new("TextButton")
PinButton.Size = UDim2.new(0, 50, 0, 26)
PinButton.Position = UDim2.new(1, -46, 0, 10)
PinButton.AnchorPoint = Vector2.new(1, 0)
PinButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
PinButton.BorderSizePixel = 0
PinButton.Text = "تثبيت"
PinButton.TextColor3 = Color3.fromRGB(255, 255, 255)
PinButton.TextSize = 10
PinButton.Font = Enum.Font.GothamBold
PinButton.ZIndex = 18
PinButton.Parent = MainFrame
Instance.new("UICorner", PinButton).CornerRadius = UDim.new(0, 6)

local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 28, 0, 26)
CloseButton.Position = UDim2.new(1, -10, 0, 10)
CloseButton.AnchorPoint = Vector2.new(1, 0)
CloseButton.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
CloseButton.BorderSizePixel = 0
CloseButton.Text = "X"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 14
CloseButton.Font = Enum.Font.GothamBold
CloseButton.ZIndex = 19
CloseButton.Parent = MainFrame
Instance.new("UICorner", CloseButton).CornerRadius = UDim.new(0, 6)

local PlayerInfoFrame = Instance.new("Frame")
PlayerInfoFrame.Size = UDim2.new(0, 200, 0, 74)
PlayerInfoFrame.Position = UDim2.new(0, 10, 0, 6)
PlayerInfoFrame.BackgroundTransparency = 1
PlayerInfoFrame.ZIndex = 15
PlayerInfoFrame.Parent = MainFrame

local WelcomeLabel = Instance.new("TextLabel")
WelcomeLabel.Size = UDim2.new(1, 0, 0, 14)
WelcomeLabel.BackgroundTransparency = 1
WelcomeLabel.Text = "نورت السكربت ياعسل"
WelcomeLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
WelcomeLabel.TextSize = 10
WelcomeLabel.Font = Enum.Font.GothamBold
WelcomeLabel.TextXAlignment = Enum.TextXAlignment.Left
WelcomeLabel.ZIndex = 16
WelcomeLabel.Parent = PlayerInfoFrame

local AvatarImage = Instance.new("ImageLabel")
AvatarImage.Size = UDim2.new(0, 36, 0, 36)
AvatarImage.Position = UDim2.new(0, 0, 0, 16)
AvatarImage.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
AvatarImage.BorderSizePixel = 0
AvatarImage.ZIndex = 16
AvatarImage.Parent = PlayerInfoFrame
Instance.new("UICorner", AvatarImage).CornerRadius = UDim.new(0, 6)
task.spawn(function() AvatarImage.Image = getHeadshotAsync(player.UserId) end)

local DisplayNameLabel = Instance.new("TextLabel")
DisplayNameLabel.Size = UDim2.new(0, 145, 0, 16)
DisplayNameLabel.Position = UDim2.new(0, 42, 0, 17)
DisplayNameLabel.BackgroundTransparency = 1
DisplayNameLabel.Text = player.DisplayName
DisplayNameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
DisplayNameLabel.TextSize = 11
DisplayNameLabel.Font = Enum.Font.GothamBold
DisplayNameLabel.TextXAlignment = Enum.TextXAlignment.Left
DisplayNameLabel.ZIndex = 16
DisplayNameLabel.Parent = PlayerInfoFrame

local UserNameLabel = Instance.new("TextLabel")
UserNameLabel.Size = UDim2.new(0, 145, 0, 15)
UserNameLabel.Position = UDim2.new(0, 42, 0, 34)
UserNameLabel.BackgroundTransparency = 1
UserNameLabel.Text = "@" .. player.Name
UserNameLabel.TextColor3 = Color3.fromRGB(195, 195, 195)
UserNameLabel.TextSize = 10
UserNameLabel.Font = Enum.Font.Gotham
UserNameLabel.TextXAlignment = Enum.TextXAlignment.Left
UserNameLabel.ZIndex = 16
UserNameLabel.Parent = PlayerInfoFrame

local StatsLabel = Instance.new("TextLabel")
StatsLabel.Size = UDim2.new(0, 130, 0, 14)
StatsLabel.Position = UDim2.new(0, 0, 0, 54)
StatsLabel.BackgroundTransparency = 1
StatsLabel.Text = "FPS: 0 | Ping: 0"
StatsLabel.TextColor3 = Color3.fromRGB(245, 245, 245)
StatsLabel.TextSize = 9
StatsLabel.Font = Enum.Font.GothamSemibold
StatsLabel.TextXAlignment = Enum.TextXAlignment.Left
StatsLabel.ZIndex = 16
StatsLabel.Parent = PlayerInfoFrame

-- ================= 3. منطقة المحتوى =================
ContentArea = Instance.new("Frame")
ContentArea.Size = UDim2.new(1, -20, 1, -132)
ContentArea.Position = UDim2.new(0, 10, 0, 82)
ContentArea.BackgroundTransparency = 1
ContentArea.ClipsDescendants = true
ContentArea.Visible = false
ContentArea.ZIndex = 15
ContentArea.Parent = MainFrame

clearContent = function()
    for _, child in ipairs(ContentArea:GetChildren()) do
        if child:IsA("GuiObject") then child:Destroy() end
    end
end

local function createBWBtn(parent, text, width, height, pos, onClick)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(0, width, 0, height)
    holder.Position = pos
    holder.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    holder.BorderSizePixel = 0
    holder.ZIndex = 16
    holder.Parent = parent
    Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 7)
    applyBWGradient(holder, 0)

    local st = Instance.new("UIStroke")
    st.Thickness = 1.1
    st.Color = Color3.fromRGB(255, 255, 255)
    st.Parent = holder
    table.insert(trackedStrokes, st)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 10
    btn.Font = Enum.Font.GothamBold
    btn.TextTruncate = Enum.TextTruncate.AtEnd
    btn.ZIndex = 17
    btn.Parent = holder

    btn.MouseButton1Click:Connect(function() onClick(btn, holder) end)
    return btn, holder
end

-- ================= ميزات الرئيسيه =================
local tafikPart, orbitAroundBox, orbitAngle = nil, false, 0
local infiniteJumpEnabled, noclipEnabled, flyEnabled = false, false, false
local flySpeed = 55
local selectedTeleportPlayer = nil
local submittedReportText = nil

local function spawnTafikAndTeleport()
    if tafikPart and tafikPart.Parent then tafikPart:Destroy() end
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    local pos = hrp and (hrp.Position + Vector3.new(0, 240, 0)) or Vector3.new(0, 300, 0)
    local part = Instance.new("Part")
    part.Size = Vector3.new(14, 2, 14)
    part.Position = pos
    part.Anchored = true
    part.Color = Color3.fromRGB(20, 20, 20)
    part.Parent = Workspace
    for _, face in ipairs({ Enum.NormalId.Top, Enum.NormalId.Bottom, Enum.NormalId.Front, Enum.NormalId.Back, Enum.NormalId.Left, Enum.NormalId.Right }) do
        local d = Instance.new("Decal")
        d.Face = face
        d.Texture = SCRIPT_IMAGE_ID
        d.Parent = part
    end
    tafikPart = part
    orbitAroundBox = false
    if hrp then hrp.CFrame = CFrame.new(pos + Vector3.new(0, 4.5, 0)) end
end

AdjustBoxGui = Instance.new("Frame")
AdjustBoxGui.Size = UDim2.new(0, 148, 0, 38)
AdjustBoxGui.Position = UDim2.new(0.5, 0, 0.82, 0)
AdjustBoxGui.AnchorPoint = Vector2.new(0.5, 0.5)
AdjustBoxGui.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
AdjustBoxGui.BorderSizePixel = 0
AdjustBoxGui.Visible = false
AdjustBoxGui.ZIndex = 25
AdjustBoxGui.Parent = ScreenGui
Instance.new("UICorner", AdjustBoxGui).CornerRadius = UDim.new(0, 8)
applyBWGradient(AdjustBoxGui, 0)

local StandBtn = Instance.new("TextButton")
StandBtn.Size = UDim2.new(0.48, -4, 0.76, 0)
StandBtn.Position = UDim2.new(0.02, 2, 0.12, 0)
StandBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
StandBtn.Text = "وقوف"
StandBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
StandBtn.TextSize = 11
StandBtn.Font = Enum.Font.GothamBold
StandBtn.ZIndex = 26
StandBtn.Parent = AdjustBoxGui
Instance.new("UICorner", StandBtn).CornerRadius = UDim.new(0, 6)

local MoveAroundBtn = Instance.new("TextButton")
MoveAroundBtn.Size = UDim2.new(0.48, -4, 0.76, 0)
MoveAroundBtn.Position = UDim2.new(0.5, 2, 0.12, 0)
MoveAroundBtn.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MoveAroundBtn.Text = "تحريك"
MoveAroundBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MoveAroundBtn.TextSize = 11
MoveAroundBtn.Font = Enum.Font.GothamBold
MoveAroundBtn.ZIndex = 26
MoveAroundBtn.Parent = AdjustBoxGui
Instance.new("UICorner", MoveAroundBtn).CornerRadius = UDim.new(0, 6)

StandBtn.MouseButton1Click:Connect(function()
    orbitAroundBox = false
    if tafikPart and tafikPart.Parent then
        local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        if hrp then hrp.CFrame = CFrame.new(tafikPart.Position + Vector3.new(0, 4.5, 0)) end
    end
end)
MoveAroundBtn.MouseButton1Click:Connect(function()
    if not tafikPart or not tafikPart.Parent then spawnTafikAndTeleport() end
    orbitAroundBox = true
end)

SelectPlayerGui = Instance.new("Frame")
SelectPlayerGui.Size = UDim2.new(0, 240, 0, 245)
SelectPlayerGui.Position = UDim2.new(0.5, 195, 0.5, 0)
SelectPlayerGui.AnchorPoint = Vector2.new(0.5, 0.5)
SelectPlayerGui.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
SelectPlayerGui.BorderSizePixel = 0
SelectPlayerGui.Visible = false
SelectPlayerGui.ZIndex = 28
SelectPlayerGui.Parent = ScreenGui
Instance.new("UICorner", SelectPlayerGui).CornerRadius = UDim.new(0, 10)
applyBWGradient(SelectPlayerGui, 45)

local SearchBox = Instance.new("TextBox")
SearchBox.Size = UDim2.new(1, -46, 0, 28)
SearchBox.Position = UDim2.new(0, 8, 0, 8)
SearchBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
SearchBox.PlaceholderText = "بحث عن لاعب..."
SearchBox.Text = ""
SearchBox.TextColor3 = Color3.fromRGB(255, 255, 255)
SearchBox.TextSize = 11
SearchBox.Font = Enum.Font.GothamBold
SearchBox.ZIndex = 29
SearchBox.Parent = SelectPlayerGui
Instance.new("UICorner", SearchBox).CornerRadius = UDim.new(0, 6)

local CloseSelectBtn = Instance.new("TextButton")
CloseSelectBtn.Size = UDim2.new(0, 28, 0, 28)
CloseSelectBtn.Position = UDim2.new(1, -8, 0, 8)
CloseSelectBtn.AnchorPoint = Vector2.new(1, 0)
CloseSelectBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
CloseSelectBtn.Text = "X"
CloseSelectBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseSelectBtn.TextSize = 13
CloseSelectBtn.Font = Enum.Font.GothamBold
CloseSelectBtn.ZIndex = 30
CloseSelectBtn.Parent = SelectPlayerGui
Instance.new("UICorner", CloseSelectBtn).CornerRadius = UDim.new(0, 6)
CloseSelectBtn.MouseButton1Click:Connect(function() SelectPlayerGui.Visible = false end)

local PlayerListScroll = Instance.new("ScrollingFrame")
PlayerListScroll.Size = UDim2.new(1, -16, 1, -48)
PlayerListScroll.Position = UDim2.new(0, 8, 0, 42)
PlayerListScroll.BackgroundTransparency = 1
PlayerListScroll.ScrollBarThickness = 3
PlayerListScroll.ZIndex = 29
PlayerListScroll.Parent = SelectPlayerGui

local PlayerListLayout = Instance.new("UIListLayout")
PlayerListLayout.Padding = UDim.new(0, 5)
PlayerListLayout.Parent = PlayerListScroll

local function rebuildPlayerList()
    for _, child in ipairs(PlayerListScroll:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    local q = string.lower(SearchBox.Text or "")
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player then
            if q == "" or string.find(string.lower(plr.Name), q, 1, true) or string.find(string.lower(plr.DisplayName), q, 1, true) then
                local isSelected = (selectedTeleportPlayer == plr)
                local item = Instance.new("TextButton")
                item.Size = UDim2.new(1, -4, 0, 38)
                item.BackgroundColor3 = isSelected and Color3.fromRGB(240, 240, 240) or Color3.fromRGB(25, 25, 25)
                item.Text = ""
                item.AutoButtonColor = false
                item.ZIndex = 30
                item.Parent = PlayerListScroll
                Instance.new("UICorner", item).CornerRadius = UDim.new(0, 6)

                local avatar = Instance.new("ImageLabel")
                avatar.Size = UDim2.new(0, 30, 0, 30)
                avatar.Position = UDim2.new(0, 5, 0.5, 0)
                avatar.AnchorPoint = Vector2.new(0, 0.5)
                avatar.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
                avatar.BorderSizePixel = 0
                avatar.Image = headshotCache[plr.UserId] or SCRIPT_IMAGE_ID
                avatar.ZIndex = 31
                avatar.Parent = item
                Instance.new("UICorner", avatar).CornerRadius = UDim.new(0, 5)

                local label = Instance.new("TextLabel")
                label.Size = UDim2.new(1, -44, 1, 0)
                label.Position = UDim2.new(0, 40, 0, 0)
                label.BackgroundTransparency = 1
                label.Text = plr.DisplayName .. " (@" .. plr.Name .. ")"
                label.TextColor3 = isSelected and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(255, 255, 255)
                label.TextSize = 10
                label.Font = Enum.Font.GothamBold
                label.TextXAlignment = Enum.TextXAlignment.Left
                label.TextTruncate = Enum.TextTruncate.AtEnd
                label.ZIndex = 31
                label.Parent = item

                task.spawn(function()
                    local thumb = getHeadshotAsync(plr.UserId)
                    if avatar and avatar.Parent then avatar.Image = thumb end
                end)

                item.MouseButton1Click:Connect(function()
                    selectedTeleportPlayer = plr
                    rebuildPlayerList()
                end)
            end
        end
    end
    task.wait()
    PlayerListScroll.CanvasSize = UDim2.new(0, 0, 0, PlayerListLayout.AbsoluteContentSize.Y + 6)
end
SearchBox:GetPropertyChangedSignal("Text"):Connect(rebuildPlayerList)

-- ================= كاشف الاعبين (حي / طايح فقط) + إشعارات طاح / انقذ =================
local playerEspEnabled = false
local espFolder = Instance.new("Folder")
espFolder.Name = "BlackEyePlayerESP"
espFolder.Parent = ScreenGui

local trackedPlayers, lastDownState, lastDownTime, playerConnections = {}, {}, {}, {}

local function isPlayerDowned(plr, char)
    if not char or not char.Parent then return true end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return true end
    local st = hum:GetState()
    if st == Enum.HumanoidStateType.Dead or st == Enum.HumanoidStateType.Ragdoll or st == Enum.HumanoidStateType.FallingDown or hum.PlatformStand then
        return true
    end
    for _, n in ipairs({ "Downed", "Knocked", "IsDowned", "Ragdolled", "KO", "Down", "IsKO", "Carried" }) do
        if char:GetAttribute(n) == true or plr:GetAttribute(n) == true then return true end
        local bv = char:FindFirstChild(n) or plr:FindFirstChild(n)
        if bv and bv:IsA("BoolValue") and bv.Value == true then return true end
    end
    return false
end

local function findNearestRescuer(targetPlayer, targetPos)
    local best, bestDist = nil, 16
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player and plr ~= targetPlayer then
            local c = plr.Character
            local r = c and c:FindFirstChild("HumanoidRootPart")
            local h = c and c:FindFirstChildOfClass("Humanoid")
            if r and h and h.Health > 0 and not isPlayerDowned(plr, c) then
                local d = (r.Position - targetPos).Magnitude
                if d < bestDist then bestDist, best = d, plr end
            end
        end
    end
    return best
end

local function handleDownStateChange(plr, char)
    if not plr or plr == player or not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local head = char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
    if not hum then return end

    local downed = isPlayerDowned(plr, char)
    local prev = lastDownState[plr]
    local now = os.clock()

    if prev == nil then
        lastDownState[plr] = downed
        return
    end

    if downed ~= prev then
        lastDownState[plr] = downed
        if isRoundEndOrIntermission() then return end

        if downed then
            lastDownTime[plr] = now
            pushAlert("down", nil, plr)
        elseif hum.Health > 0 and (now - (lastDownTime[plr] or 0)) <= 20 then
            local pos = head and head.Position or Vector3.zero
            local rescuer = findNearestRescuer(plr, pos)
            if rescuer then
                pushAlert("revive", rescuer, plr)
            end
        end
    end
end

local function hookPlayerCharacter(plr, char)
    if playerConnections[plr] then
        for _, conn in ipairs(playerConnections[plr]) do
            pcall(function() conn:Disconnect() end)
        end
    end
    playerConnections[plr] = {}
    lastDownState[plr] = nil

    task.defer(function()
        if char and char.Parent then
            lastDownState[plr] = isPlayerDowned(plr, char)
        end
    end)

    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        table.insert(playerConnections[plr], hum.HealthChanged:Connect(function()
            handleDownStateChange(plr, char)
        end))
        table.insert(playerConnections[plr], hum.StateChanged:Connect(function()
            handleDownStateChange(plr, char)
        end))
    end

    table.insert(playerConnections[plr], char.AttributeChanged:Connect(function()
        handleDownStateChange(plr, char)
    end))
    table.insert(playerConnections[plr], plr.AttributeChanged:Connect(function()
        handleDownStateChange(plr, char)
    end))
end

for _, plr in ipairs(Players:GetPlayers()) do
    if plr ~= player then
        task.spawn(function() getHeadshotAsync(plr.UserId) end)
        if plr.Character then hookPlayerCharacter(plr, plr.Character) end
        plr.CharacterAdded:Connect(function(c) hookPlayerCharacter(plr, c) end)
    end
end

Players.PlayerAdded:Connect(function(plr)
    if plr ~= player then
        task.spawn(function() getHeadshotAsync(plr.UserId) end)
        plr.CharacterAdded:Connect(function(c) hookPlayerCharacter(plr, c) end)
        if SelectPlayerGui.Visible then rebuildPlayerList() end
    end
end)

local function removePlayerESP(plr)
    local d = trackedPlayers[plr]
    if d and d.billboard then d.billboard:Destroy() end
    trackedPlayers[plr] = nil
end

local function ensurePlayerESP(plr)
    if plr == player or not playerEspEnabled then return end
    local char = plr.Character
    local head = char and (char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart"))
    if not head then return end
    if trackedPlayers[plr] then trackedPlayers[plr].billboard.Adornee = head return end

    local bb = Instance.new("BillboardGui")
    bb.Size = UDim2.new(0, 176, 0, 44)
    bb.StudsOffset = Vector3.new(0, 2.8, 0)
    bb.AlwaysOnTop = true
    bb.Adornee = head
    bb.Parent = espFolder

    local box = Instance.new("Frame")
    box.Size = UDim2.new(1, 0, 1, 0)
    box.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    box.BackgroundTransparency = 0.35
    box.BorderSizePixel = 0
    box.Parent = bb
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 8)
    applyBWGradient(box, 15)

    local av = Instance.new("ImageLabel")
    av.Size = UDim2.new(0, 32, 0, 32)
    av.Position = UDim2.new(0, 6, 0.5, 0)
    av.AnchorPoint = Vector2.new(0, 0.5)
    av.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    av.BorderSizePixel = 0
    av.Parent = box
    Instance.new("UICorner", av).CornerRadius = UDim.new(0, 6)
    task.spawn(function() if av.Parent then av.Image = getHeadshotAsync(plr.UserId) end end)

    local nl = Instance.new("TextLabel")
    nl.Size = UDim2.new(1, -48, 0, 18)
    nl.Position = UDim2.new(0, 44, 0, 4)
    nl.BackgroundTransparency = 1
    nl.Text = plr.DisplayName
    nl.TextColor3 = Color3.fromRGB(255, 255, 255)
    nl.TextSize = 11
    nl.Font = Enum.Font.GothamBold
    nl.TextXAlignment = Enum.TextXAlignment.Left
    nl.Parent = box

    local ml = Instance.new("TextLabel")
    ml.Size = UDim2.new(1, -48, 0, 16)
    ml.Position = UDim2.new(0, 44, 0, 22)
    ml.BackgroundTransparency = 1
    ml.Text = "0m | حي"
    ml.TextColor3 = Color3.fromRGB(235, 235, 235)
    ml.TextSize = 10
    ml.Font = Enum.Font.GothamSemibold
    ml.TextXAlignment = Enum.TextXAlignment.Left
    ml.Parent = box

    trackedPlayers[plr] = { billboard = bb, metaLabel = ml }
end

local function refreshPlayers()
    local myRoot = player.Character and (player.Character:FindFirstChild("HumanoidRootPart") or player.Character:FindFirstChild("Head"))

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player then
            local char = plr.Character
            local head = char and (char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart"))
            if char and head then
                handleDownStateChange(plr, char)
                if playerEspEnabled then
                    ensurePlayerESP(plr)
                    local d = trackedPlayers[plr]
                    if d then
                        local dist = myRoot and math.floor((head.Position - myRoot.Position).Magnitude * 0.28) or 0
                        local downed = isPlayerDowned(plr, char)
                        d.metaLabel.Text = string.format("%dm | %s", dist, downed and "طايح" or "حي")
                    end
                end
            else
                removePlayerESP(plr)
            end
        end
    end

    if not playerEspEnabled then
        for plr in pairs(trackedPlayers) do removePlayerESP(plr) end
    end
end

Players.PlayerRemoving:Connect(function(plr)
    pushLeaveBanner(plr)
    removePlayerESP(plr)
    if playerConnections[plr] then
        for _, conn in ipairs(playerConnections[plr]) do pcall(function() conn:Disconnect() end) end
        playerConnections[plr] = nil
    end
    lastDownState[plr] = nil
    lastDownTime[plr] = nil
    if selectedTeleportPlayer == plr then selectedTeleportPlayer = nil end
    if SelectPlayerGui.Visible then rebuildPlayerList() end
end)

-- ================= التبويبات =================
local function openTab(tabName)
    if not MainFrame.Visible then return end
    clearContent()
    ContentArea.Visible = true

    if tabName == "Home" then
        createBWBtn(ContentArea, infiniteJumpEnabled and "قفز لانهائي: مفعل" or "قفز لانهائي", 142, 26, UDim2.new(0, 0, 0, 0), function(b)
            infiniteJumpEnabled = not infiniteJumpEnabled
            b.Text = infiniteJumpEnabled and "قفز لانهائي: مفعل" or "قفز لانهائي"
        end)
        createBWBtn(ContentArea, "تافيك", 142, 26, UDim2.new(0, 0, 0, 32), function()
            spawnTafikAndTeleport()
        end)
        createBWBtn(ContentArea, "تعديل المربع", 142, 26, UDim2.new(0, 0, 0, 64), function()
            AdjustBoxGui.Visible = not AdjustBoxGui.Visible
        end)
        createBWBtn(ContentArea, playerEspEnabled and "كاشف الاعبين: مفعل" or "كاشف الاعبين", 142, 26, UDim2.new(0, 0, 0, 96), function(b)
            playerEspEnabled = not playerEspEnabled
            b.Text = playerEspEnabled and "كاشف الاعبين: مفعل" or "كاشف الاعبين"
            refreshPlayers()
        end)
        createBWBtn(ContentArea, "انتقال عند اي لاعب طايح", 142, 26, UDim2.new(0, 0, 0, 128), function()
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= player and plr.Character and isPlayerDowned(plr, plr.Character) then
                    local tr = plr.Character:FindFirstChild("HumanoidRootPart")
                    local mr = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
                    if tr and mr then mr.CFrame = tr.CFrame + Vector3.new(0, 3, 0) end
                    break
                end
            end
        end)

        createBWBtn(ContentArea, "انتقال عند اي لاعب", 136, 26, UDim2.new(0, 150, 0, 0), function()
            if selectedTeleportPlayer and selectedTeleportPlayer.Character then
                local tr = selectedTeleportPlayer.Character:FindFirstChild("HumanoidRootPart")
                local mr = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
                if tr and mr then mr.CFrame = tr.CFrame + Vector3.new(0, 3, 0) end
            end
        end)
        createBWBtn(ContentArea, "اختيار لاعب للانتقال", 154, 26, UDim2.new(0, 292, 0, 0), function()
            SelectPlayerGui.Visible = not SelectPlayerGui.Visible
            if SelectPlayerGui.Visible then rebuildPlayerList() end
        end)
        createBWBtn(ContentArea, noclipEnabled and "اختراق جدران: مفعل" or "اختراق جدران", 142, 26, UDim2.new(0, 150, 0, 32), function(b)
            noclipEnabled = not noclipEnabled
            b.Text = noclipEnabled and "اختراق جدران: مفعل" or "اختراق جدران"
        end)
        createBWBtn(ContentArea, flyEnabled and "طيران: مفعل" or "طيران", 142, 26, UDim2.new(0, 150, 0, 64), function(b)
            flyEnabled = not flyEnabled
            b.Text = flyEnabled and "طيران: مفعل" or "طيران"
        end)
        createBWBtn(ContentArea, "ترسيت", 142, 26, UDim2.new(0, 150, 0, 96), function()
            local h = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
            if h then h.Health = 0 end
        end)

    elseif tabName == "Settings" then
        createBWBtn(ContentArea, "إعادة موقع الأيقونة", 130, 30, UDim2.new(0, 0, 0, 4), function()
            isIconPinned = false
            pinnedIconPos = nil
            PinIconButton.Text = "تثبيت الصوره"
            PinIconButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
            PinIconButton.TextColor3 = Color3.fromRGB(255, 255, 255)
            IconContainer.Position = UDim2.new(0, 40, 0.3, 0)
        end)
        createBWBtn(ContentArea, "تغيير لون السكربت", 130, 30, UDim2.new(0, 136, 0, 4), function()
            currentThemeIndex = (currentThemeIndex % #colorThemes) + 1
            applyThemeToAll()
        end)

        local reportPanel = Instance.new("Frame")
        reportPanel.Size = UDim2.new(1, 0, 0, 42)
        reportPanel.Position = UDim2.new(0, 0, 0, 44)
        reportPanel.BackgroundTransparency = 1
        reportPanel.Visible = submittedReportText ~= nil
        reportPanel.ZIndex = 18
        reportPanel.Parent = ContentArea

        createBWBtn(ContentArea, "الابلاغ عن مشكله في السكربت", 178, 30, UDim2.new(0, 272, 0, 4), function()
            reportPanel.Visible = not reportPanel.Visible
        end)

        local reportBox = Instance.new("TextBox")
        reportBox.Size = UDim2.new(0, 195, 0, 32)
        reportBox.Position = UDim2.new(0, 0, 0, 4)
        reportBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        reportBox.BorderSizePixel = 0
        reportBox.PlaceholderText = "اكتب المشكلة هنا..."
        reportBox.PlaceholderColor3 = Color3.fromRGB(160, 160, 160)
        reportBox.Text = submittedReportText or ""
        reportBox.TextColor3 = Color3.fromRGB(255, 255, 255)
        reportBox.TextSize = 11
        reportBox.Font = Enum.Font.GothamBold
        reportBox.ZIndex = 19
        reportBox.Parent = reportPanel
        Instance.new("UICorner", reportBox).CornerRadius = UDim.new(0, 6)

        local submitBtn
        submitBtn = createBWBtn(reportPanel, submittedReportText and "تم ارسال بلاغك بنجاح" or "ارسال بلاغ", 136, 32, UDim2.new(0, 201, 0, 4), function(btn)
            if submittedReportText then return end
            local txt = string.match(reportBox.Text or "", "^%s*(.-)%s*$")
            if txt ~= "" then
                submittedReportText = txt
                btn.Text = "تم ارسال بلاغك بنجاح"
            end
        end)

        createBWBtn(reportPanel, "التراجع عن البلاغ", 107, 32, UDim2.new(0, 343, 0, 4), function()
            submittedReportText = nil
            reportBox.Text = ""
            if submitBtn then submitBtn.Text = "ارسال بلاغ" end
        end)

    elseif tabName == "ServerInfo" then
        createBWBtn(ContentArea, "نسخ رمز السيرفر", 104, 30, UDim2.new(0, 0, 0, 4), function(btn)
            if setclipboard then
                pcall(setclipboard, tostring(game.JobId))
                btn.Text = "تم النسخ"
                task.delay(1.5, function() if btn.Parent then btn.Text = "نسخ رمز السيرفر" end end)
            end
        end)
        createBWBtn(ContentArea, "اعادة الدخول الى السيرفر", 122, 30, UDim2.new(0, 109, 0, 4), function()
            pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, player) end)
        end)
        createBWBtn(ContentArea, "سيرفر ثاني", 86, 30, UDim2.new(0, 236, 0, 4), function()
            task.spawn(function()
                local ok, res = pcall(function()
                    return HttpService:JSONDecode(game:HttpGet("https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=50"))
                end)
                if ok and res and res.data then
                    for _, srv in ipairs(res.data) do
                        if srv.id ~= game.JobId and srv.playing < srv.maxPlayers then
                            pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, srv.id, player) end)
                            break
                        end
                    end
                end
            end)
        end)
        createBWBtn(ContentArea, leaveAlertsEnabled and "تنبيه المغادرة: مفعل" or "تنبيه المغادرة: مطفى", 123, 30, UDim2.new(0, 327, 0, 4), function(btn)
            leaveAlertsEnabled = not leaveAlertsEnabled
            btn.Text = leaveAlertsEnabled and "تنبيه المغادرة: مفعل" or "تنبيه المغادرة: مطفى"
        end)
    end
end

-- ================= 4. الأزرار الثلاثة السفلية =================
local ButtonsContainer = Instance.new("Frame")
ButtonsContainer.Size = UDim2.new(0, 440, 0, 36)
ButtonsContainer.Position = UDim2.new(0.5, 0, 1, -10)
ButtonsContainer.AnchorPoint = Vector2.new(0.5, 1)
ButtonsContainer.BackgroundTransparency = 1
ButtonsContainer.ZIndex = 15
ButtonsContainer.Parent = MainFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.FillDirection = Enum.FillDirection.Horizontal
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
UIListLayout.Padding = UDim.new(0, 8)
UIListLayout.Parent = ButtonsContainer

local function createTabButton(text)
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(0, 138, 0, 32)
    holder.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    holder.BorderSizePixel = 0
    holder.ZIndex = 16
    holder.Parent = ButtonsContainer
    Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 8)
    applyBWGradient(holder, 15)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 11
    btn.Font = Enum.Font.GothamBold
    btn.ZIndex = 17
    btn.Parent = holder
    return btn
end

local HomeBtn = createTabButton("الرئيسيه")
local SettingsBtn = createTabButton("الاعدادت")
local ServerInfoBtn = createTabButton("معلومات السيرفر")

HomeBtn.MouseButton1Click:Connect(function() openTab("Home") end)
SettingsBtn.MouseButton1Click:Connect(function() openTab("Settings") end)
ServerInfoBtn.MouseButton1Click:Connect(function() openTab("ServerInfo") end)

-- ================= 5. التحكم والحلقات =================
CloseButton.MouseButton1Click:Connect(function()
    setMenuVisible(false)
end)

PinIconButton.MouseButton1Click:Connect(function()
    isIconPinned = not isIconPinned
    if isIconPinned then
        pinnedIconPos = clampPositionToViewport(IconContainer.Position, Vector2.new(68, 68))
        IconContainer.Position = pinnedIconPos
        PinIconButton.Text = "مثبته"
        PinIconButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
        PinIconButton.TextColor3 = Color3.fromRGB(0, 0, 0)
    else
        pinnedIconPos = nil
        PinIconButton.Text = "تثبيت الصوره"
        PinIconButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
        PinIconButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
end)

PinButton.MouseButton1Click:Connect(function()
    isMenuPinned = not isMenuPinned
    PinButton.Text = isMenuPinned and "مثبت" or "تثبيت"
    PinButton.BackgroundColor3 = isMenuPinned and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(25, 25, 25)
    PinButton.TextColor3 = isMenuPinned and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(255, 255, 255)
end)

UserInputService.JumpRequest:Connect(function()
    if infiniteJumpEnabled then
        local h = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
        if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

RunService.Stepped:Connect(function()
    if noclipEnabled and player.Character then
        for _, p in ipairs(player.Character:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = false end
        end
    end
end)

-- تشغيل شاشة الأنميشين + عداد 1% إلى 100% خلال 3 ثوانٍ
local splashDone = false
task.spawn(function()
    local duration = 3
    local t0 = os.clock()
    while not splashDone do
        local elapsed = os.clock() - t0
        local pct = math.clamp(math.floor((elapsed / duration) * 99) + 1, 1, 100)
        LoadingPercentLabel.Text = tostring(pct) .. "%"
        SplashBarFill.Size = UDim2.new(pct / 100, 0, 1, 0)
        if elapsed >= duration then
            LoadingPercentLabel.Text = "100%"
            SplashBarFill.Size = UDim2.new(1, 0, 1, 0)
            splashDone = true
            break
        end
        RunService.RenderStepped:Wait()
    end

    task.wait(0.25)
    SplashBarBg.Visible = false
    LoadingPercentLabel.Visible = false
    AnimeTagLabel.Visible = false

    local welcomeIn = TweenService:Create(SplashWelcomeLabel, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        TextTransparency = 0
    })
    welcomeIn:Play()
    welcomeIn.Completed:Wait()

    task.wait(1.0)

    local fadeOut = TweenService:Create(SplashFrame, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        BackgroundTransparency = 1
    })
    TweenService:Create(AnimeStage, TweenInfo.new(0.5), { BackgroundTransparency = 1 }):Play()
    TweenService:Create(AnimeAvatar, TweenInfo.new(0.5), { ImageTransparency = 1 }):Play()
    TweenService:Create(AnimeAuraRing, TweenInfo.new(0.5), { BackgroundTransparency = 1 }):Play()
    TweenService:Create(SplashWelcomeLabel, TweenInfo.new(0.5), { TextTransparency = 1, TextStrokeTransparency = 1 }):Play()
    fadeOut:Play()
    fadeOut.Completed:Wait()
    SplashFrame:Destroy()
end)

local startTime, frameCount, lastFpsTime, currentFps, lastEspRefresh = os.clock(), 0, os.clock(), 0, 0

RunService.RenderStepped:Connect(function(dt)
    updateDeviceScale()

    if isIconPinned and pinnedIconPos then
        IconContainer.Position = pinnedIconPos
    end

    if SplashFrame and SplashFrame.Parent and not splashDone then
        AnimeAuraGrad.Rotation = (AnimeAuraGrad.Rotation + dt * 210) % 360
        AnimeAvatar.Rotation = math.sin(os.clock() * 4.5) * 4
        local pulse = 1 + math.sin(os.clock() * 6) * 0.04
        AnimeAvatar.Size = UDim2.new(0, 240 * pulse, 0, 240 * pulse)
        AnimeAuraRing.Size = UDim2.new(0, 270 * pulse, 0, 270 * pulse)

        for _, line in ipairs(speedLines) do
            local newX = line.Position.X.Scale - dt * 1.4
            if newX < -0.2 then
                newX = 1.05
                line.Position = UDim2.new(newX, 0, math.random(), 0)
            else
                line.Position = UDim2.new(newX, 0, line.Position.Y.Scale, line.Position.Y.Offset)
            end
        end
    end

    SkullsHolder.Rotation = (SkullsHolder.Rotation + dt * 75) % 360
    RingGradient.Rotation = (RingGradient.Rotation + dt * 110) % 360

    if orbitAroundBox and tafikPart and tafikPart.Parent then
        local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        if hrp then
            orbitAngle = (orbitAngle + dt * 2.2) % (math.pi * 2)
            local targetPos = tafikPart.Position + Vector3.new(math.cos(orbitAngle) * 9.5, 3.5, math.sin(orbitAngle) * 9.5)
            hrp.CFrame = CFrame.lookAt(targetPos, tafikPart.Position + Vector3.new(0, 3.5, 0))
        end
    end

    if flyEnabled and player.Character then
        local hrp = player.Character:FindFirstChild("HumanoidRootPart")
        local hum = player.Character:FindFirstChildOfClass("Humanoid")
        local cam = Workspace.CurrentCamera
        if hrp and hum and cam then
            local moveDir = hum.MoveDirection
            hrp.AssemblyLinearVelocity = Vector3.zero
            if moveDir.Magnitude > 0 then
                local camFlat = Vector3.new(cam.CFrame.LookVector.X, 0, cam.CFrame.LookVector.Z)
                local rightFlat = Vector3.new(cam.CFrame.RightVector.X, 0, cam.CFrame.RightVector.Z)
                local desired = (camFlat * moveDir.Z + rightFlat * moveDir.X)
                if desired.Magnitude > 0.01 then
                    hrp.CFrame = hrp.CFrame + desired.Unit * (flySpeed * dt)
                end
                hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + cam.CFrame.LookVector)
            end
        end
    end

    local now = os.clock()
    if now - lastEspRefresh >= 0.2 then
        lastEspRefresh = now
        refreshPlayers()
    end

    local elapsed = math.floor(now - startTime)
    TimerLabel.Text = string.format("%02d:%02d:%02d", math.floor(elapsed / 3600), math.floor((elapsed % 3600) / 60), elapsed % 60)

    frameCount += 1
    if now - lastFpsTime >= 0.5 then
        currentFps = math.floor(frameCount / (now - lastFpsTime))
        frameCount = 0
        lastFpsTime = now
        local ping = 0
        pcall(function() ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
        StatsLabel.Text = string.format("FPS: %d | Ping: %d", currentFps, ping)
    end
end)

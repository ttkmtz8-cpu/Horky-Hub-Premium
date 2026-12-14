-- [[ HORKY FPS BOOSTER // PREMIUM GOLD EDITION v40.0 // BY @futx.mtzedits ]] --
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local Stats = game:GetService("Stats")
local Terrain = Workspace:FindFirstChildOfClass("Terrain")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer and LocalPlayer:FindFirstChildOfClass("PlayerGui")

local displayNick = "MTZ"
pcall(function()
    if LocalPlayer then
        displayNick = (LocalPlayer.DisplayName ~= "" and LocalPlayer.DisplayName) or LocalPlayer.Name
    end
end)

local Config = {
    ProfileUserId = 3653582648,
    ScriptYear = "2026",
    ScriptDate = "14/12/2026",
    Version = "v40.0 GOLD",
    HubName = "HORKY HUB",
    Creator = "@futx.mtzedits",
    DiscordLink = "https://discord.gg/AtZBvZBVm",
    ValidKey = "MTZUGOLD2026",
    KeyChannelHint = "Entre no Discord, va ate o canal de key e pegue a chave atualizada.",
    DimmerTransparency = 0.65,
    LoadingDuration = 3.6
}

local function attachGui(gui)
    local ok = pcall(function()
        if gethui then
            gui.Parent = gethui()
            return
        end
        gui.Parent = CoreGui
    end)
    if not ok or not gui.Parent then
        gui.Parent = PlayerGui or CoreGui
    end
end

for _, container in ipairs({ CoreGui, PlayerGui }) do
    if container then
        for _, v in ipairs(container:GetChildren()) do
            if v.Name == "Horky_Hub_Premium_v40" or v.Name == "Horky_Hub_Free_v39" or v.Name == "MTZ_Hub_Premium_v40" or v.Name == "MTZ_Hub_Free_v39" then
                pcall(function() v:Destroy() end)
            end
        end
    end
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Horky_Hub_Premium_v40"
ScreenGui.IgnoreGuiInset = true
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
attachGui(ScreenGui)

local PurpleMain = Color3.fromRGB(155, 75, 255)
local PurpleSoft = Color3.fromRGB(195, 140, 255)
local DarkBg = Color3.fromRGB(10, 8, 17)
local CardBg = Color3.fromRGB(19, 15, 30)
local BorderMuted = Color3.fromRGB(68, 44, 112)
local GrayBase = Color3.fromRGB(145, 148, 155)
local autoKillVfx = false
local isUnlocked = false

local Backup = {
    Parts = {},
    Decals = {},
    SurfaceApps = {},
    VfxEnabled = {},
    LightsEnabled = {},
    LightingProps = {
        GlobalShadows = Lighting.GlobalShadows,
        FogEnd = Lighting.FogEnd,
        FogStart = Lighting.FogStart,
        Brightness = Lighting.Brightness,
        Ambient = Lighting.Ambient,
        OutdoorAmbient = Lighting.OutdoorAmbient,
        EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
        EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale
    },
    LightingHidden = {},
    TerrainDecoration = nil
}

pcall(function()
    if Terrain and gethiddenproperty then
        Backup.TerrainDecoration = gethiddenproperty(Terrain, "Decoration")
    end
end)

local function round(parent, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = parent
    return c
end

local function stroke(parent, color, thickness)
    local s = Instance.new("UIStroke")
    s.Color = color or PurpleMain
    s.Thickness = thickness or 1
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
    s.Parent = parent
    return s
end

-- Dimmer Tech Glass Full Screen
local GlassDimmer = Instance.new("Frame")
GlassDimmer.Name = "TechGlassDimmer"
GlassDimmer.Parent = ScreenGui
GlassDimmer.BackgroundColor3 = Color3.fromRGB(6, 4, 12)
GlassDimmer.BackgroundTransparency = Config.DimmerTransparency
GlassDimmer.Position = UDim2.new(-0.2, 0, -0.2, 0)
GlassDimmer.Size = UDim2.new(1.4, 0, 1.4, 0)
GlassDimmer.ZIndex = 1
GlassDimmer.Visible = false
GlassDimmer.Active = false

-- Tela de Carregamento Full Screen
local LoadingScreen = Instance.new("Frame")
LoadingScreen.Name = "FullScreenLoading"
LoadingScreen.Parent = ScreenGui
LoadingScreen.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
LoadingScreen.BackgroundTransparency = 0
LoadingScreen.Position = UDim2.new(-0.2, 0, -0.2, 0)
LoadingScreen.Size = UDim2.new(1.4, 0, 1.4, 0)
LoadingScreen.ZIndex = 100
LoadingScreen.Active = true

local LoadCard = Instance.new("Frame")
LoadCard.Parent = LoadingScreen
LoadCard.BackgroundColor3 = CardBg
LoadCard.BackgroundTransparency = 0.1
LoadCard.Position = UDim2.new(0.5, -152, 0.5, -84)
LoadCard.Size = UDim2.new(0, 304, 0, 168)
LoadCard.ZIndex = 101
round(LoadCard, 14)
local lcStroke = stroke(LoadCard, PurpleMain, 1.2)

local LoadTitle = Instance.new("TextLabel")
LoadTitle.Parent = LoadCard
LoadTitle.BackgroundTransparency = 1
LoadTitle.Position = UDim2.new(0, 12, 0, 14)
LoadTitle.Size = UDim2.new(1, -24, 0, 20)
LoadTitle.Font = Enum.Font.GothamBold
LoadTitle.Text = Config.HubName .. " // " .. Config.Version
LoadTitle.TextColor3 = PurpleSoft
LoadTitle.TextSize = 12.5
LoadTitle.ZIndex = 102

local LoadSub = Instance.new("TextLabel")
LoadSub.Parent = LoadCard
LoadSub.BackgroundTransparency = 1
LoadSub.Position = UDim2.new(0, 12, 0, 38)
LoadSub.Size = UDim2.new(1, -24, 0, 18)
LoadSub.Font = Enum.Font.GothamSemibold
LoadSub.Text = "INICIANDO " .. Config.HubName .. "..."
LoadSub.TextColor3 = Color3.fromRGB(220, 212, 240)
LoadSub.TextSize = 8.5
LoadSub.ZIndex = 102

local BarTrack = Instance.new("Frame")
BarTrack.Parent = LoadCard
BarTrack.BackgroundColor3 = DarkBg
BarTrack.Position = UDim2.new(0, 20, 0, 70)
BarTrack.Size = UDim2.new(1, -40, 0, 10)
BarTrack.ZIndex = 102
round(BarTrack, 10)
stroke(BarTrack, BorderMuted, 1)

local BarFill = Instance.new("Frame")
BarFill.Parent = BarTrack
BarFill.BackgroundColor3 = PurpleMain
BarFill.Size = UDim2.new(0, 0, 1, 0)
BarFill.ZIndex = 103
round(BarFill, 10)

local LoadPct = Instance.new("TextLabel")
LoadPct.Parent = LoadCard
LoadPct.BackgroundTransparency = 1
LoadPct.Position = UDim2.new(0, 20, 0, 86)
LoadPct.Size = UDim2.new(1, -40, 0, 16)
LoadPct.Font = Enum.Font.GothamBold
LoadPct.Text = "0%"
LoadPct.TextColor3 = PurpleSoft
LoadPct.TextSize = 8.5
LoadPct.ZIndex = 102

local SkipLoadBtn = Instance.new("TextButton")
SkipLoadBtn.Parent = LoadCard
SkipLoadBtn.BackgroundColor3 = DarkBg
SkipLoadBtn.BackgroundTransparency = 0.15
SkipLoadBtn.Position = UDim2.new(0.5, -66, 0, 118)
SkipLoadBtn.Size = UDim2.new(0, 132, 0, 26)
SkipLoadBtn.Font = Enum.Font.GothamBold
SkipLoadBtn.Text = "PULAR"
SkipLoadBtn.TextColor3 = Color3.fromRGB(235, 226, 250)
SkipLoadBtn.TextSize = 8.5
SkipLoadBtn.ZIndex = 103
round(SkipLoadBtn, 8)
stroke(SkipLoadBtn, BorderMuted, 1)

-- Sistema de Key Full Screen
local KeyOverlay = Instance.new("Frame")
KeyOverlay.Name = "KeySystemOverlay"
KeyOverlay.Parent = ScreenGui
KeyOverlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
KeyOverlay.BackgroundTransparency = 0.18
KeyOverlay.Position = UDim2.new(-0.2, 0, -0.2, 0)
KeyOverlay.Size = UDim2.new(1.4, 0, 1.4, 0)
KeyOverlay.ZIndex = 90
KeyOverlay.Visible = false
KeyOverlay.Active = true

local KeyCard = Instance.new("Frame")
KeyCard.Parent = KeyOverlay
KeyCard.BackgroundColor3 = CardBg
KeyCard.BackgroundTransparency = 0.12
KeyCard.Position = UDim2.new(0.5, -152, 0.5, -118)
KeyCard.Size = UDim2.new(0, 304, 0, 236)
KeyCard.ZIndex = 91
round(KeyCard, 14)
local kcStroke = stroke(KeyCard, PurpleMain, 1.2)

local KeyTitle = Instance.new("TextLabel")
KeyTitle.Parent = KeyCard
KeyTitle.BackgroundTransparency = 1
KeyTitle.Position = UDim2.new(0, 12, 0, 12)
KeyTitle.Size = UDim2.new(1, -24, 0, 20)
KeyTitle.Font = Enum.Font.GothamBold
KeyTitle.Text = Config.HubName .. " // PREMIUM"
KeyTitle.TextColor3 = PurpleSoft
KeyTitle.TextSize = 11.5
KeyTitle.ZIndex = 92

local KeyStatus = Instance.new("TextLabel")
KeyStatus.Parent = KeyCard
KeyStatus.BackgroundTransparency = 1
KeyStatus.Position = UDim2.new(0, 16, 0, 36)
KeyStatus.Size = UDim2.new(1, -32, 0, 24)
KeyStatus.Font = Enum.Font.GothamSemibold
KeyStatus.Text = "Insira sua key do canal no Discord para desbloquear"
KeyStatus.TextColor3 = Color3.fromRGB(214, 206, 232)
KeyStatus.TextSize = 8.5
KeyStatus.TextWrapped = true
KeyStatus.ZIndex = 92

local KeyInput = Instance.new("TextBox")
KeyInput.Parent = KeyCard
KeyInput.BackgroundColor3 = DarkBg
KeyInput.BackgroundTransparency = 0.15
KeyInput.Position = UDim2.new(0, 16, 0, 70)
KeyInput.Size = UDim2.new(1, -32, 0, 34)
KeyInput.Font = Enum.Font.GothamBold
KeyInput.PlaceholderText = "Digite a key..."
KeyInput.PlaceholderColor3 = Color3.fromRGB(130, 118, 160)
KeyInput.Text = ""
KeyInput.TextColor3 = Color3.fromRGB(245, 240, 255)
KeyInput.TextSize = 9.5
KeyInput.ClearTextOnFocus = false
KeyInput.ZIndex = 92
round(KeyInput, 9)
stroke(KeyInput, BorderMuted, 1)

local CheckKeyBtn = Instance.new("TextButton")
CheckKeyBtn.Parent = KeyCard
CheckKeyBtn.BackgroundColor3 = DarkBg
CheckKeyBtn.BackgroundTransparency = 0.15
CheckKeyBtn.Position = UDim2.new(0, 16, 0, 114)
CheckKeyBtn.Size = UDim2.new(1, -32, 0, 32)
CheckKeyBtn.Font = Enum.Font.GothamBold
CheckKeyBtn.Text = "VALIDAR KEY"
CheckKeyBtn.TextColor3 = PurpleSoft
CheckKeyBtn.TextSize = 9.5
CheckKeyBtn.ZIndex = 92
round(CheckKeyBtn, 9)
stroke(CheckKeyBtn, PurpleMain, 1)

local GetKeyBtn = Instance.new("TextButton")
GetKeyBtn.Parent = KeyCard
GetKeyBtn.BackgroundColor3 = DarkBg
GetKeyBtn.BackgroundTransparency = 0.15
GetKeyBtn.Position = UDim2.new(0, 16, 0, 154)
GetKeyBtn.Size = UDim2.new(1, -32, 0, 32)
GetKeyBtn.Font = Enum.Font.GothamBold
GetKeyBtn.Text = "PEGAR KEY"
GetKeyBtn.TextColor3 = Color3.fromRGB(238, 232, 250)
GetKeyBtn.TextSize = 9.5
GetKeyBtn.ZIndex = 92
round(GetKeyBtn, 9)
stroke(GetKeyBtn, BorderMuted, 1)

local GetKeyModal = Instance.new("Frame")
GetKeyModal.Parent = KeyOverlay
GetKeyModal.BackgroundColor3 = CardBg
GetKeyModal.BackgroundTransparency = 0.08
GetKeyModal.Position = UDim2.new(0.5, -152, 0.5, -110)
GetKeyModal.Size = UDim2.new(0, 304, 0, 220)
GetKeyModal.Visible = false
GetKeyModal.ZIndex = 95
round(GetKeyModal, 14)
local gkmStroke = stroke(GetKeyModal, PurpleMain, 1.2)

local gkmTitle = Instance.new("TextLabel")
gkmTitle.Parent = GetKeyModal
gkmTitle.BackgroundTransparency = 1
gkmTitle.Position = UDim2.new(0, 12, 0, 12)
gkmTitle.Size = UDim2.new(1, -24, 0, 20)
gkmTitle.Font = Enum.Font.GothamBold
gkmTitle.Text = "COMO PEGAR A KEY"
gkmTitle.TextColor3 = PurpleSoft
gkmTitle.TextSize = 11.5
gkmTitle.ZIndex = 96

local gkmSteps = Instance.new("TextLabel")
gkmSteps.Parent = GetKeyModal
gkmSteps.BackgroundTransparency = 1
gkmSteps.Position = UDim2.new(0, 16, 0, 38)
gkmSteps.Size = UDim2.new(1, -32, 0, 68)
gkmSteps.Font = Enum.Font.GothamSemibold
gkmSteps.Text = Config.KeyChannelHint .. "\n1. Entre no Discord pelo link abaixo.\n2. Abra o canal de key e pegue a chave.\n3. Cole na tela anterior e valide."
gkmSteps.TextColor3 = Color3.fromRGB(224, 218, 240)
gkmSteps.TextSize = 8.5
gkmSteps.TextWrapped = true
gkmSteps.TextXAlignment = Enum.TextXAlignment.Left
gkmSteps.TextYAlignment = Enum.TextYAlignment.Top
gkmSteps.ZIndex = 96

local gkmDiscordText = Instance.new("TextLabel")
gkmDiscordText.Parent = GetKeyModal
gkmDiscordText.BackgroundColor3 = DarkBg
gkmDiscordText.BackgroundTransparency = 0.2
gkmDiscordText.Position = UDim2.new(0, 16, 0, 114)
gkmDiscordText.Size = UDim2.new(1, -32, 0, 26)
gkmDiscordText.Font = Enum.Font.GothamBold
gkmDiscordText.Text = Config.DiscordLink
gkmDiscordText.TextColor3 = PurpleSoft
gkmDiscordText.TextSize = 8.5
gkmDiscordText.ZIndex = 96
round(gkmDiscordText, 8)
stroke(gkmDiscordText, BorderMuted, 1)

local gkmCopyBtn = Instance.new("TextButton")
gkmCopyBtn.Parent = GetKeyModal
gkmCopyBtn.BackgroundColor3 = DarkBg
gkmCopyBtn.BackgroundTransparency = 0.15
gkmCopyBtn.Position = UDim2.new(0, 16, 0, 152)
gkmCopyBtn.Size = UDim2.new(0.5, -20, 0, 30)
gkmCopyBtn.Font = Enum.Font.GothamBold
gkmCopyBtn.Text = "COPIAR LINK"
gkmCopyBtn.TextColor3 = PurpleSoft
gkmCopyBtn.TextSize = 8.5
gkmCopyBtn.ZIndex = 96
round(gkmCopyBtn, 8)
stroke(gkmCopyBtn, PurpleMain, 1)

local gkmBackBtn = Instance.new("TextButton")
gkmBackBtn.Parent = GetKeyModal
gkmBackBtn.BackgroundColor3 = Color3.fromRGB(36, 14, 28)
gkmBackBtn.BackgroundTransparency = 0.15
gkmBackBtn.Position = UDim2.new(0.5, 4, 0, 152)
gkmBackBtn.Size = UDim2.new(0.5, -20, 0, 30)
gkmBackBtn.Font = Enum.Font.GothamBold
gkmBackBtn.Text = "VOLTAR"
gkmBackBtn.TextColor3 = Color3.fromRGB(255, 130, 165)
gkmBackBtn.TextSize = 8.5
gkmBackBtn.ZIndex = 96
round(gkmBackBtn, 8)
stroke(gkmBackBtn, Color3.fromRGB(165, 55, 95), 1)

GetKeyBtn.MouseButton1Click:Connect(function() GetKeyModal.Visible = true end)
gkmBackBtn.MouseButton1Click:Connect(function() GetKeyModal.Visible = false end)
gkmCopyBtn.MouseButton1Click:Connect(function()
    pcall(function() if setclipboard then setclipboard(Config.DiscordLink) end end)
    gkmCopyBtn.Text = "COPIADO"
    task.delay(1.2, function() if gkmCopyBtn then gkmCopyBtn.Text = "COPIAR LINK" end end)
end)

-- Botão Flutuante e Janela Principal
local FloatBtn = Instance.new("TextButton")
FloatBtn.Name = "FloatBtn"
FloatBtn.Parent = ScreenGui
FloatBtn.BackgroundColor3 = DarkBg
FloatBtn.BackgroundTransparency = 0.15
FloatBtn.Position = UDim2.new(0.03, 0, 0.36, 0)
FloatBtn.Size = UDim2.new(0, 38, 0, 38)
FloatBtn.ZIndex = 20
FloatBtn.Active = true
FloatBtn.Draggable = true
FloatBtn.Visible = false
FloatBtn.Text = ""
round(FloatBtn, 999)
local fbStroke = stroke(FloatBtn, PurpleMain, 1.4)

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = DarkBg
MainFrame.BackgroundTransparency = 0.1
MainFrame.Position = UDim2.new(0.5, -158, 0.5, -146)
MainFrame.Size = UDim2.new(0, 316, 0, 292)
MainFrame.ZIndex = 10
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.ClipsDescendants = true
round(MainFrame, 14)
local mfStroke = stroke(MainFrame, PurpleMain, 1.2)

local isOpen = false
FloatBtn.MouseButton1Click:Connect(function()
    if not isUnlocked then return end
    isOpen = not isOpen
    MainFrame.Visible = isOpen
end)

CheckKeyBtn.MouseButton1Click:Connect(function()
    local typed = string.gsub(KeyInput.Text, "^%s*(.-)%s*$", "%1")
    if typed == Config.ValidKey then
        isUnlocked = true
        KeyOverlay.Visible = false
        FloatBtn.Visible = true
        MainFrame.Visible = true
        isOpen = true
    else
        KeyStatus.Text = "Key invalida. Clique em PEGAR KEY e pegue no canal do Discord."
        KeyStatus.TextColor3 = Color3.fromRGB(255, 115, 145)
    end
end)

local TopBar = Instance.new("Frame")
TopBar.Parent = MainFrame
TopBar.BackgroundColor3 = CardBg
TopBar.BackgroundTransparency = 0.2
TopBar.Position = UDim2.new(0, 10, 0, 10)
TopBar.Size = UDim2.new(1, -20, 0, 28)
TopBar.ZIndex = 11
round(TopBar, 9)
stroke(TopBar, BorderMuted, 1)

local Title = Instance.new("TextLabel")
Title.Parent = TopBar
Title.BackgroundTransparency = 1
Title.Position = UDim2.new(0, 8, 0, 0)
Title.Size = UDim2.new(0.36, 0, 1, 0)
Title.Font = Enum.Font.GothamBold
Title.Text = Config.HubName .. " // " .. Config.Version
Title.TextColor3 = PurpleSoft
Title.TextSize = 8.5
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.ZIndex = 12

local StatsLabel = Instance.new("TextLabel")
StatsLabel.Parent = TopBar
StatsLabel.BackgroundTransparency = 1
StatsLabel.Position = UDim2.new(0.37, 0, 0, 0)
StatsLabel.Size = UDim2.new(0.50, 0, 1, 0)
StatsLabel.Font = Enum.Font.GothamBold
StatsLabel.Text = "FPS: 60 | PING: 0ms"
StatsLabel.TextColor3 = Color3.fromRGB(185, 135, 255)
StatsLabel.TextSize = 8
StatsLabel.TextXAlignment = Enum.TextXAlignment.Right
StatsLabel.ZIndex = 12

local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = TopBar
CloseBtn.BackgroundColor3 = Color3.fromRGB(115, 24, 54)
CloseBtn.BackgroundTransparency = 0.15
CloseBtn.Position = UDim2.new(1, -24, 0.5, -9)
CloseBtn.Size = UDim2.new(0, 18, 0, 18)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 8.5
CloseBtn.ZIndex = 12
round(CloseBtn, 999)
CloseBtn.MouseButton1Click:Connect(function()
    isOpen = false
    MainFrame.Visible = false
end)

local TabBar = Instance.new("Frame")
TabBar.Parent = MainFrame
TabBar.BackgroundColor3 = CardBg
TabBar.BackgroundTransparency = 0.25
TabBar.Position = UDim2.new(0, 10, 0, 44)
TabBar.Size = UDim2.new(1, -20, 0, 24)
TabBar.ZIndex = 11
round(TabBar, 9)
stroke(TabBar, BorderMuted, 1)

local tabNames = { "OTIMIZACAO", "PERFIL", "CREDITOS", "DISCORD" }
local tabButtons, tabPages = {}, {}

for i, name in ipairs(tabNames) do
    local btn = Instance.new("TextButton")
    btn.Parent = TabBar
    btn.BackgroundTransparency = 1
    btn.Position = UDim2.new((i - 1) / 4, 2, 0, 0)
    btn.Size = UDim2.new(0.25, -4, 1, 0)
    btn.Font = Enum.Font.GothamBold
    btn.Text = name
    btn.TextColor3 = (i == 1) and PurpleSoft or Color3.fromRGB(145, 132, 175)
    btn.TextSize = 7.8
    btn.ZIndex = 12
    tabButtons[i] = btn

    local page = Instance.new("ScrollingFrame")
    page.Parent = MainFrame
    page.BackgroundTransparency = 1
    page.Position = UDim2.new(0, 10, 0, 74)
    page.Size = UDim2.new(1, -20, 1, -84)
    page.CanvasSize = UDim2.new(0, 0, 0, 256)
    page.ScrollBarThickness = 2
    page.ScrollBarImageColor3 = PurpleMain
    page.ClipsDescendants = true
    page.Visible = (i == 1)
    page.ZIndex = 11
    tabPages[i] = page

    btn.MouseButton1Click:Connect(function()
        for idx, p in ipairs(tabPages) do
            p.Visible = (idx == i)
            tabButtons[idx].TextColor3 = (idx == i) and PurpleSoft or Color3.fromRGB(145, 132, 175)
        end
    end)
end

local PageOpt, PageProfile, PageCredits, PageDiscord = tabPages[1], tabPages[2], tabPages[3], tabPages[4]

local function makeToggle(parent, index, text, defaultOn, callback)
    local yPos = 4 + (index - 1) * 35
    local btn = Instance.new("TextButton")
    btn.Parent = parent
    btn.BackgroundColor3 = CardBg
    btn.BackgroundTransparency = 0.2
    btn.Position = UDim2.new(0, 4, 0, yPos)
    btn.Size = UDim2.new(1, -12, 0, 28)
    btn.Font = Enum.Font.GothamBold
    btn.Text = text .. ": [ " .. (defaultOn and "ON" or "OFF") .. " ]"
    btn.TextColor3 = Color3.fromRGB(236, 228, 250)
    btn.TextSize = 8.5
    btn.ZIndex = 12
    round(btn, 8)
    local s = stroke(btn, defaultOn and PurpleMain or BorderMuted, 1)
    local state = defaultOn
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.Text = text .. ": [ " .. (state and "ON" or "OFF") .. " ]"
        s.Color = state and PurpleMain or BorderMuted
        pcall(function() callback(state) end)
    end)
    return btn
end

local function makeAction(parent, yPos, text, callback)
    local btn = Instance.new("TextButton")
    btn.Parent = parent
    btn.BackgroundColor3 = CardBg
    btn.BackgroundTransparency = 0.2
    btn.Position = UDim2.new(0, 4, 0, yPos)
    btn.Size = UDim2.new(1, -12, 0, 28)
    btn.Font = Enum.Font.GothamBold
    btn.Text = text
    btn.TextColor3 = PurpleSoft
    btn.TextSize = 8.5
    btn.ZIndex = 12
    round(btn, 8)
    stroke(btn, PurpleMain, 1)
    btn.MouseButton1Click:Connect(function()
        pcall(callback)
    end)
    return btn
end

local function makeCard(parent, yPos, height, titleText, bodyText)
    local card = Instance.new("Frame")
    card.Parent = parent
    card.BackgroundColor3 = CardBg
    card.BackgroundTransparency = 0.2
    card.Position = UDim2.new(0, 4, 0, yPos)
    card.Size = UDim2.new(1, -12, 0, height)
    card.ZIndex = 12
    round(card, 10)
    stroke(card, BorderMuted, 1)

    local tLbl = Instance.new("TextLabel")
    tLbl.Parent = card
    tLbl.BackgroundTransparency = 1
    tLbl.Position = UDim2.new(0, 10, 0, 6)
    tLbl.Size = UDim2.new(1, -20, 0, 16)
    tLbl.Font = Enum.Font.GothamBold
    tLbl.Text = titleText
    tLbl.TextColor3 = PurpleSoft
    tLbl.TextSize = 9
    tLbl.TextXAlignment = Enum.TextXAlignment.Left
    tLbl.ZIndex = 13

    local bLbl = Instance.new("TextLabel")
    bLbl.Parent = card
    bLbl.BackgroundTransparency = 1
    bLbl.Position = UDim2.new(0, 10, 0, 24)
    bLbl.Size = UDim2.new(1, -20, 1, -28)
    bLbl.Font = Enum.Font.GothamSemibold
    bLbl.Text = bodyText
    bLbl.TextColor3 = Color3.fromRGB(224, 218, 240)
    bLbl.TextSize = 8.5
    bLbl.TextWrapped = true
    bLbl.TextXAlignment = Enum.TextXAlignment.Left
    bLbl.TextYAlignment = Enum.TextYAlignment.Top
    bLbl.ZIndex = 13
    return card
end

local function isPlayerCharacter(inst)
    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character and inst:IsDescendantOf(p.Character) then return true end
    end
    return false
end

local function isDecorName(nameStr)
    local n = string.lower(nameStr)
    return string.find(n, "leaf") or string.find(n, "foliage") or string.find(n, "grass") or string.find(n, "bush") or string.find(n, "decor") or string.find(n, "prop") or string.find(n, "tree")
end

local function setGrayMode(enabled)
    if enabled then
        pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
        for _, v in ipairs(Workspace:GetDescendants()) do
            pcall(function()
                if not isPlayerCharacter(v) then
                    if v:IsA("BasePart") then
                        if not Backup.Parts[v] then
                            Backup.Parts[v] = { Material = v.Material, Color = v.Color, CastShadow = v.CastShadow, Reflectance = v.Reflectance, Transparency = v.Transparency }
                        end
                        v.Material = Enum.Material.SmoothPlastic
                        v.Color = GrayBase
                        v.CastShadow = false
                        v.Reflectance = 0
                        if v:IsA("MeshPart") and not Backup.Parts[v].TextureID then
                            Backup.Parts[v].TextureID = v.TextureID
                            v.TextureID = ""
                        end
                    elseif v:IsA("SpecialMesh") then
                        if not Backup.Parts[v] then Backup.Parts[v] = { TextureId = v.TextureId } end
                        v.TextureId = ""
                    elseif v:IsA("Decal") or v:IsA("Texture") then
                        if not Backup.Decals[v] then Backup.Decals[v] = { Parent = v.Parent, Transparency = v.Transparency } end
                        v.Transparency = 1
                    elseif v:IsA("SurfaceAppearance") then
                        if not Backup.SurfaceApps[v] then Backup.SurfaceApps[v] = { Parent = v.Parent } end
                        v.Parent = nil
                    end
                end
            end)
        end
    else
        for v, data in pairs(Backup.Parts) do
            pcall(function()
                if v and v.Parent and v:IsA("BasePart") then
                    v.Material = data.Material
                    v.Color = data.Color
                    v.CastShadow = data.CastShadow
                    v.Reflectance = data.Reflectance
                    v.Transparency = data.Transparency
                    if v:IsA("MeshPart") and data.TextureID then v.TextureID = data.TextureID end
                elseif v and v.Parent and v:IsA("SpecialMesh") and data.TextureId then
                    v.TextureId = data.TextureId
                end
            end)
        end
        for v, data in pairs(Backup.Decals) do
            pcall(function() if v and data.Parent then v.Parent = data.Parent v.Transparency = data.Transparency end end)
        end
        for v, data in pairs(Backup.SurfaceApps) do
            pcall(function() if v and data.Parent then v.Parent = data.Parent end end)
        end
    end
end

local function setCleanSky(enabled)
    if enabled then
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 9e9
        Lighting.FogStart = 9e9
        Lighting.Brightness = 2
        Lighting.Ambient = Color3.fromRGB(165, 165, 165)
        Lighting.OutdoorAmbient = Color3.fromRGB(175, 175, 175)
        Lighting.EnvironmentDiffuseScale = 0
        Lighting.EnvironmentSpecularScale = 0
        for _, effect in ipairs(Lighting:GetChildren()) do
            if effect:IsA("PostEffect") or effect:IsA("Atmosphere") or effect:IsA("Clouds") or effect:IsA("Sky") then
                if not Backup.LightingHidden[effect] then
                    Backup.LightingHidden[effect] = { Parent = effect.Parent, Enabled = (effect:IsA("PostEffect") and effect.Enabled or nil) }
                end
                if effect:IsA("PostEffect") then effect.Enabled = false end
                if effect:IsA("Atmosphere") or effect:IsA("Clouds") or effect:IsA("Sky") then effect.Parent = nil end
            end
        end
        if Terrain then
            Terrain.WaterWaveSize = 0
            Terrain.WaterWaveSpeed = 0
            Terrain.WaterReflectance = 0
            pcall(function() if sethiddenproperty then sethiddenproperty(Terrain, "Decoration", false) end end)
        end
    else
        Lighting.GlobalShadows = Backup.LightingProps.GlobalShadows
        Lighting.FogEnd = Backup.LightingProps.FogEnd
        Lighting.FogStart = Backup.LightingProps.FogStart
        Lighting.Brightness = Backup.LightingProps.Brightness
        Lighting.Ambient = Backup.LightingProps.Ambient
        Lighting.OutdoorAmbient = Backup.LightingProps.OutdoorAmbient
        Lighting.EnvironmentDiffuseScale = Backup.LightingProps.EnvironmentDiffuseScale
        Lighting.EnvironmentSpecularScale = Backup.LightingProps.EnvironmentSpecularScale
        for effect, data in pairs(Backup.LightingHidden) do
            pcall(function()
                if effect and data.Parent then
                    effect.Parent = data.Parent
                    if data.Enabled ~= nil and effect:IsA("PostEffect") then effect.Enabled = data.Enabled end
                end
            end)
        end
        if Terrain and Backup.TerrainDecoration ~= nil then
            pcall(function() if sethiddenproperty then sethiddenproperty(Terrain, "Decoration", Backup.TerrainDecoration) end end)
        end
    end
end

local function killSingleVfx(v, enableRestore)
    if enableRestore and v then
        if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Fire") or v:IsA("Smoke") or v:IsA("Sparkles") or v:IsA("Beam") then
            if Backup.VfxEnabled[v] == nil then Backup.VfxEnabled[v] = v.Enabled end
            v.Enabled = false
        elseif v:IsA("PointLight") or v:IsA("SpotLight") or v:IsA("SurfaceLight") then
            if Backup.LightsEnabled[v] == nil then Backup.LightsEnabled[v] = v.Enabled end
            v.Enabled = false
        elseif v:IsA("Explosion") then
            v.BlastPressure = 0
            v.BlastRadius = 0
            v.Visible = false
        end
    elseif not enableRestore then
        for vfx, wasEnabled in pairs(Backup.VfxEnabled) do
            pcall(function() if vfx and vfx.Parent then vfx.Enabled = wasEnabled end end)
        end
        for lgt, wasEnabled in pairs(Backup.LightsEnabled) do
            pcall(function() if lgt and lgt.Parent then lgt.Enabled = wasEnabled end end)
        end
    end
end

local function setZeroVfx(enabled)
    if enabled then
        for _, v in ipairs(Workspace:GetDescendants()) do pcall(function() killSingleVfx(v, true) end) end
        for _, d in ipairs(Lighting:GetDescendants()) do pcall(function() killSingleVfx(d, true) end) end
    else
        killSingleVfx(nil, false)
    end
end

local function setMapDecor(hidden)
    for _, v in ipairs(Workspace:GetDescendants()) do
        pcall(function()
            if not isPlayerCharacter(v) and (v:IsA("BasePart") or v:IsA("MeshPart")) and not v.CanCollide and isDecorName(v.Name) then
                if hidden then
                    if not Backup.Parts[v] then Backup.Parts[v] = { Transparency = v.Transparency } end
                    v.Transparency = 1
                elseif Backup.Parts[v] and Backup.Parts[v].Transparency ~= nil then
                    v.Transparency = Backup.Parts[v].Transparency
                end
            end
        end)
    end
end

makeToggle(PageOpt, 1, "TUDO CINZA SEM TEXTURA", false, setGrayMode)
makeToggle(PageOpt, 2, "CEU LIMPO (SEM SKY EXAGERADO)", false, setCleanSky)
makeToggle(PageOpt, 3, "ZERO VFX & EFEITOS PESADOS", false, setZeroVfx)
makeToggle(PageOpt, 4, "ESCONDER DECORATIVOS DO MAPA", false, setMapDecor)
makeToggle(PageOpt, 5, "BLOQUEAR NOVOS VFX AO VIVO", false, function(state) autoKillVfx = state end)
makeToggle(PageOpt, 6, "TELA TECH GLASS ESCURA (BRILHO)", false, function(state) GlassDimmer.Visible = state end)
makeAction(PageOpt, 214, "DESTRAVAR FPS CAP (999 FPS)", function()
    pcall(function() if setfpscap then setfpscap(999) end end)
end)

local ProfileCard = Instance.new("Frame")
ProfileCard.Parent = PageProfile
ProfileCard.BackgroundColor3 = CardBg
ProfileCard.BackgroundTransparency = 0.2
ProfileCard.Position = UDim2.new(0, 4, 0, 4)
ProfileCard.Size = UDim2.new(1, -12, 0, 84)
ProfileCard.ZIndex = 12
round(ProfileCard, 10)
stroke(ProfileCard, BorderMuted, 1)

local AvatarImg = Instance.new("ImageLabel")
AvatarImg.Parent = ProfileCard
AvatarImg.BackgroundColor3 = DarkBg
AvatarImg.Position = UDim2.new(0, 10, 0.5, -27)
AvatarImg.Size = UDim2.new(0, 54, 0, 54)
AvatarImg.ZIndex = 13
round(AvatarImg, 999)
local avStroke = stroke(AvatarImg, PurpleMain, 1.2)

local ProfileInfo = Instance.new("TextLabel")
ProfileInfo.Parent = ProfileCard
ProfileInfo.BackgroundTransparency = 1
ProfileInfo.Position = UDim2.new(0, 72, 0, 8)
ProfileInfo.Size = UDim2.new(1, -80, 1, -16)
ProfileInfo.Font = Enum.Font.GothamSemibold
ProfileInfo.Text = "NICK: " .. displayNick .. "\nID: " .. tostring(Config.ProfileUserId) .. "\nCREDITOS: " .. Config.Creator .. "\nDATA: " .. Config.ScriptDate
ProfileInfo.TextColor3 = Color3.fromRGB(238, 232, 250)
ProfileInfo.TextSize = 8.5
ProfileInfo.TextWrapped = true
ProfileInfo.TextXAlignment = Enum.TextXAlignment.Left
ProfileInfo.ZIndex = 13

task.spawn(function()
    pcall(function()
        local content = Players:GetUserThumbnailAsync(Config.ProfileUserId, Enum.ThumbnailType.AvatarBust, Enum.ThumbnailSize.Size150x150)
        if content then AvatarImg.Image = content end
    end)
end)

makeCard(
    PageProfile,
    96,
    68,
    "STATUS DO PERFIL",
    "Perfil sincronizado com a foto do avatar e ID " .. tostring(Config.ProfileUserId) .. " (" .. Config.ScriptYear .. ")."
)

makeCard(
    PageCredits,
    4,
    80,
    "CREDITOS // " .. Config.Creator,
    "Hub: " .. Config.HubName .. "\nCreditos: " .. Config.Creator .. "\nVersao: " .. Config.Version .. " (" .. Config.ScriptDate .. ")"
)
makeCard(
    PageCredits,
    92,
    68,
    "VISUAL & SISTEMA",
    "Interface roxa e preta Tech Glass com sistema de key e controles reversiveis."
)

makeCard(PageDiscord, 4, 62, "COMUNIDADE NO DISCORD", "Convite: " .. Config.DiscordLink)
makeAction(PageDiscord, 74, "COPIAR LINK DO DISCORD", function()
    pcall(function() if setclipboard then setclipboard(Config.DiscordLink) end end)
end)

local loadingDone = false
local function finishLoading()
    if loadingDone then return end
    loadingDone = true
    BarFill.Size = UDim2.new(1, 0, 1, 0)
    LoadPct.Text = "100%"
    LoadSub.Text = "CONCLUIDO"
    LoadingScreen.Visible = false
    KeyOverlay.Visible = true
end

SkipLoadBtn.MouseButton1Click:Connect(finishLoading)

task.spawn(function()
    local elapsed = 0
    while elapsed < Config.LoadingDuration and not loadingDone do
        local dt = RunService.RenderStepped:Wait()
        elapsed = elapsed + dt
        local progress = math.clamp(elapsed / Config.LoadingDuration, 0, 1)
        BarFill.Size = UDim2.new(progress, 0, 1, 0)
        LoadPct.Text = tostring(math.floor(progress * 100)) .. "%"
        if progress >= 0.72 then
            LoadSub.Text = "PREPARANDO ACESSO GOLD..."
        elseif progress >= 0.35 then
            LoadSub.Text = "SINCRONIZANDO MODULOS..."
        end
    end
    finishLoading()
end)

Workspace.DescendantAdded:Connect(function(v)
    if autoKillVfx then task.defer(function() pcall(function() killSingleVfx(v, true) end) end) end
end)

local frameCount, lastTick = 0, tick()
RunService.RenderStepped:Connect(function()
    local wave = (math.sin(tick() * 3) + 1) * 0.5
    local livePurple = Color3.fromRGB(130 + math.floor(wave * 55), 55 + math.floor(wave * 60), 255)
    fbStroke.Color = livePurple
    mfStroke.Color = livePurple
    avStroke.Color = livePurple
    lcStroke.Color = livePurple
    kcStroke.Color = livePurple
    gkmStroke.Color = livePurple
    BarFill.BackgroundColor3 = livePurple

    frameCount = frameCount + 1
    if tick() - lastTick >= 0.5 then
        local currentFps = math.floor(frameCount / (tick() - lastTick))
        local pingMs = 0
        pcall(function()
            local pingItem = Stats.Network.ServerStatsItem["Data Ping"]
            if pingItem then pingMs = math.floor(pingItem:GetValue()) end
        end)
        StatsLabel.Text = string.format("FPS: %d | PING: %dms", currentFps, pingMs)
        frameCount = 0
        lastTick = tick()
    end
end)

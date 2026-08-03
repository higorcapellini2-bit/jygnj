--[[
    LOAD FAST — foco em entrar no servidor o mais rápido possível

    Otimizações:
    1. startTime na linha 1 absoluta — cronômetro mais preciso
    2. Set3dRenderingEnabled mantido desligado via Heartbeat até game.Loaded
    3. Players removido (não usado)
    4. Heartbeat pós-render em vez de RenderStepped — mais imediato
    5. HUD fica 10s visível
]]

local startTime = os.clock() -- linha 1: antes de qualquer coisa

local TeleportService = game:GetService("TeleportService")
local ReplicatedFirst = game:GetService("ReplicatedFirst")
local RunService      = game:GetService("RunService")
local CoreGui         = game:GetService("CoreGui")

-- ── PERFORMANCE ───────────────────────────────────────────────────────────────
pcall(function() RunService:Set3dRenderingEnabled(false) end)
settings().Rendering.QualityLevel = 1
pcall(function() ReplicatedFirst:RemoveDefaultLoadingScreen() end)

-- Mantém render desligado caso o Roblox tente reativar antes de game.Loaded
local renderLock
renderLock = RunService.Heartbeat:Connect(function()
    pcall(function() RunService:Set3dRenderingEnabled(false) end)
end)

-- ── GUI ───────────────────────────────────────────────────────────────────────
local gui = Instance.new("ScreenGui")
gui.Name = "LoadFastHUD"
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999999999
gui.ResetOnSpawn = false
gui.Parent = CoreGui

local bg = Instance.new("Frame")
bg.Size = UDim2.new(1, 0, 1, 0)
bg.BackgroundColor3 = Color3.new(0, 0, 0)
bg.BorderSizePixel = 0
bg.Parent = gui

-- ── HUD (filho do gui, não do bg) ────────────────────────────────────────────
local hud = Instance.new("Frame")
hud.Size = UDim2.new(0, 360, 0, 64)
hud.Position = UDim2.new(0.5, -180, 0, 16)
hud.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
hud.BackgroundTransparency = 0.1
hud.BorderSizePixel = 0
hud.Parent = gui
Instance.new("UICorner", hud).CornerRadius = UDim.new(0, 12)
local stroke = Instance.new("UIStroke", hud)
stroke.Color = Color3.fromRGB(255, 255, 255)
stroke.Transparency = 0.88
stroke.Thickness = 1

local dot = Instance.new("Frame", hud)
dot.Size = UDim2.new(0, 10, 0, 10)
dot.Position = UDim2.new(0, 18, 0.5, -5)
dot.BackgroundColor3 = Color3.fromRGB(255, 200, 60)
dot.BorderSizePixel = 0
Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

local statusLabel = Instance.new("TextLabel", hud)
statusLabel.Size = UDim2.new(0, 200, 0, 20)
statusLabel.Position = UDim2.new(0, 36, 0.5, -18)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "Conectando..."
statusLabel.TextColor3 = Color3.fromRGB(190, 190, 190)
statusLabel.TextSize = 13
statusLabel.Font = Enum.Font.GothamMedium
statusLabel.TextXAlignment = Enum.TextXAlignment.Left

local timerLabel = Instance.new("TextLabel", hud)
timerLabel.Size = UDim2.new(0, 200, 0, 28)
timerLabel.Position = UDim2.new(0, 36, 0.5, 0)
timerLabel.BackgroundTransparency = 1
timerLabel.Text = "0.00s"
timerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
timerLabel.TextSize = 22
timerLabel.Font = Enum.Font.GothamBold
timerLabel.TextXAlignment = Enum.TextXAlignment.Left

local subLabel = Instance.new("TextLabel", hud)
subLabel.Size = UDim2.new(0, 120, 1, 0)
subLabel.Position = UDim2.new(1, -130, 0, 0)
subLabel.BackgroundTransparency = 1
subLabel.Text = "tempo de\ncarregamento"
subLabel.TextColor3 = Color3.fromRGB(100, 100, 100)
subLabel.TextSize = 11
subLabel.Font = Enum.Font.Gotham
subLabel.TextXAlignment = Enum.TextXAlignment.Right
subLabel.TextYAlignment = Enum.TextYAlignment.Center

-- ── CONTADOR ──────────────────────────────────────────────────────────────────
local counterConn
counterConn = RunService.Heartbeat:Connect(function()
    timerLabel.Text = string.format("%.2fs", os.clock() - startTime)
    dot.BackgroundTransparency = math.abs(math.sin(os.clock() * 3)) * 0.5
end)

-- ── FECHAR ────────────────────────────────────────────────────────────────────
local closed = false
local function closeScreen()
    if closed then return end
    closed = true
    counterConn:Disconnect()

    local finalTime = os.clock() - startTime

    dot.BackgroundColor3 = Color3.fromRGB(80, 220, 120)
    dot.BackgroundTransparency = 0
    statusLabel.Text = "Carregado!"
    statusLabel.TextColor3 = Color3.fromRGB(80, 220, 120)
    timerLabel.Text = string.format("%.2fs", finalTime)
    timerLabel.TextColor3 = Color3.fromRGB(80, 220, 120)

    task.delay(10, function()
        if gui then gui:Destroy() end
    end)
end

-- ── FLUXO ────────────────────────────────────────────────────────────────────
task.spawn(function()
    -- Passo 1: aguarda assets
    if not game:IsLoaded() then
        game.Loaded:Wait()
    end

    -- Passo 2: libera o render lock e reativa
    renderLock:Disconnect()
    pcall(function() RunService:Set3dRenderingEnabled(true) end)

    -- Passo 3: remove tela preta
    bg:Destroy()
    statusLabel.Text = "Entrando..."

    -- Passo 4: Heartbeat é mais imediato que RenderStepped
    -- dispara assim que o engine processa o próximo tick com render ativo
    RunService.Heartbeat:Wait()

    closeScreen()
end)

-- Segurança: fecha em 15s no pior caso
task.delay(15, function()
    renderLock:Disconnect()
    pcall(function() RunService:Set3dRenderingEnabled(true) end)
    if not closed then closeScreen() end
end)

-- ── TELEPORTE ─────────────────────────────────────────────────────────────────
TeleportService.LocalPlayerTeleporting:Connect(function()
    pcall(function() RunService:Set3dRenderingEnabled(false) end)
    local tpGui = Instance.new("ScreenGui")
    tpGui.IgnoreGuiInset = true
    local tpBg = Instance.new("Frame", tpGui)
    tpBg.Size = UDim2.new(1, 0, 1, 0)
    tpBg.BackgroundColor3 = Color3.new(0, 0, 0)
    tpBg.BorderSizePixel = 0
    pcall(function() TeleportService:SetTeleportGui(tpGui) end)
    tpGui.Parent = CoreGui
end)

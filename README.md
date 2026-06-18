-- ============================================
-- 99 NOITES NA FLORESTA - PAINEL QA v4.0
-- EXECUTOR: DELTA (Mobile/PC)
-- Compatível: PC | CELULAR | TABLET
-- ============================================

-- Detecção de plataforma
local Platform = {
    isMobile = (game:GetService("UserInputService").TouchEnabled and not game:GetService("UserInputService").KeyboardEnabled) or false,
    isPC = game:GetService("UserInputService").KeyboardEnabled or false,
    isTablet = (game:GetService("UserInputService").TouchEnabled and game:GetService("UserInputService").KeyboardEnabled) or false
}
local deviceType = Platform.isMobile and "MOBILE" or Platform.isTablet and "TABLET" or "PC"

-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CollectionService = game:GetService("CollectionService")
local HttpService = game:GetService("HttpService")
local TweenService = game:GetService("TweenService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- Verificar Delta
local isDelta = identifyexecutor and identifyexecutor():find("Delta") or false
if isDelta then
    print("[QA] Delta detectado - Otimizando...")
end

-- ============================================
-- CONFIGURAÇÕES POR PLATAFORMA
-- ============================================
local UIConfig = {
    mobile = { scale = 1.3, buttonH = 50, fontSize = 16, padding = 8 },
    tablet = { scale = 1.1, buttonH = 45, fontSize = 15, padding = 7 },
    pc = { scale = 1.0, buttonH = 38, fontSize = 13, padding = 5 }
}
local cfg = Platform.isMobile and UIConfig.mobile or Platform.isTablet and UIConfig.tablet or UIConfig.pc

-- ============================================
-- ESTADO
-- ============================================
local ESP = { players = false, items = false, children = false, mobs = false, collectables = false }
local Fly, Noclip, InfiniteJump, AutoFarm, AutoCollect = false, false, false, false, false
local WalkSpeed, JumpPower, FlySpeed = 70, 140, 80
local ESPHighlights, ESPBillboards = {}, {}
local lastESPUpdate = 0
local Spectating, SpectateTarget = false, nil
local FlyBV = nil
local SessionLogs = {}
local panelOpen, currentTab = true, "movement"
local ESPColors = {
    players = Color3.fromRGB(255, 0, 0), items = Color3.fromRGB(255, 255, 0),
    children = Color3.fromRGB(0, 255, 255), mobs = Color3.fromRGB(255, 50, 50),
    collectables = Color3.fromRGB(100, 255, 100)
}

-- ============================================
-- TRADUÇÕES
-- ============================================
local T = {
    ["pt-BR"] = {
        title = "99 Noites QA", movement = "Movimento", teleport = "Teleporte",
        visual = "Visual", auto = "Auto", spectator = "Espectador", debug = "Debug", info = "Info",
        fly = "Fly", noclip = "Noclip", infJump = "Pulo Infinito", speed = "Velocidade",
        jump = "Pulo", flySpeed = "Vel. Fly", tpCampfire = "Fogueira", tpChest = "Baú",
        tpSpawn = "Spawn", tpBoss = "Boss", tpSecret = "Secreta", bringAll = "Bring All",
        espP = "ESP Jogadores", espI = "ESP Itens", espC = "ESP Crianças",
        espM = "ESP Mobs", espCol = "ESP Coleta", autoFarm = "Auto Farm",
        autoCollect = "Auto Coleta", refresh = "Atualizar", stopSpec = "Parar",
        export = "Exportar", clear = "Limpar", resetD = "Restaurar", resetC = "Reset Char",
        copyC = "Copiar Coord", fps = "FPS", ping = "Ping", coords = "Pos",
        players = "Jogadores", items = "Itens", on = "ON", off = "OFF"
    },
    ["en"] = {
        title = "99 Nights QA", movement = "Movement", teleport = "Teleport",
        visual = "Visual", auto = "Auto", spectator = "Spectator", debug = "Debug", info = "Info",
        fly = "Fly", noclip = "Noclip", infJump = "Inf Jump", speed = "Speed",
        jump = "Jump", flySpeed = "Fly Speed", tpCampfire = "Campfire", tpChest = "Chest",
        tpSpawn = "Spawn", tpBoss = "Boss", tpSecret = "Secret", bringAll = "Bring All",
        espP = "ESP Players", espI = "ESP Items", espC = "ESP Children",
        espM = "ESP Mobs", espCol = "ESP Collect", autoFarm = "Auto Farm",
        autoCollect = "Auto Collect", refresh = "Refresh", stopSpec = "Stop",
        export = "Export", clear = "Clear", resetD = "Reset", resetC = "Reset Char",
        copyC = "Copy Coords", fps = "FPS", ping = "Ping", coords = "Pos",
        players = "Players", items = "Items", on = "ON", off = "OFF"
    },
    ["es"] = {
        title = "99 Noches QA", movement = "Movimiento", teleport = "Teleporte",
        visual = "Visual", auto = "Auto", spectator = "Espectador", debug = "Debug", info = "Info",
        fly = "Volar", noclip = "Noclip", infJump = "Salto Inf", speed = "Velocidad",
        jump = "Salto", flySpeed = "Vel Vuelo", tpCampfire = "Hoguera", tpChest = "Cofre",
        tpSpawn = "Spawn", tpBoss = "Boss", tpSecret = "Secreta", bringAll = "Traer Todo",
        espP = "ESP Jugadores", espI = "ESP Items", espC = "ESP Niños",
        espM = "ESP Mobs", espCol = "ESP Recol", autoFarm = "Auto Farm",
        autoCollect = "Auto Recol", refresh = "Actualizar", stopSpec = "Parar",
        export = "Exportar", clear = "Limpiar", resetD = "Restablecer", resetC = "Reiniciar",
        copyC = "Copiar Coord", fps = "FPS", ping = "Latencia", coords = "Pos",
        players = "Jugadores", items = "Items", on = "ON", off = "OFF"
    }
}
local lang = "pt-BR"
local TL = T[lang]

-- ============================================
-- UTILITÁRIOS
-- ============================================
local function Log(action, details)
    table.insert(SessionLogs, {time = os.date("%H:%M:%S"), action = action, details = details or ""})
    if #SessionLogs > 500 then table.remove(SessionLogs, 1) end
end
local function GetChar() return player.Character end
local function GetRoot() local c = GetChar() return c and c:FindFirstChild("HumanoidRootPart") end
local function GetHum() local c = GetChar() return c and c:FindFirstChild("Humanoid") end

-- ============================================
-- ANTI-BAN (DELTA)
-- ============================================
local function AntiBan()
    local old = hookmetamethod(game, "__namecall", function(s, ...)
        local m = getnamecallmethod()
        local a = {...}
        if (m == "FireServer" or m == "InvokeServer") and a[1] then
            local rn = typeof(a[1]) == "string" and a[1] or ""
            local blocked = {"Ban", "Kick", "Report", "Detect", "AntiCheat", "Flag", "AC_", "Cheat", "Moderation"}
            for _, p in ipairs(blocked) do if rn:find(p) then return nil end end
        end
        if m == "Kick" then return nil end
        return old(s, ...)
    end)
    pcall(function() setfpscap(144) end)
end
AntiBan()

-- ============================================
-- ESP (OTIMIZADO PARA DELTA)
-- ============================================
local function ClearESP()
    for _, h in pairs(ESPHighlights) do if h then h:Destroy() end end
    for _, b in pairs(ESPBillboards) do if b then b:Destroy() end end
    table.clear(ESPHighlights); table.clear(ESPBillboards)
end

local function UpdateESP()
    local any = ESP.players or ESP.items or ESP.children or ESP.mobs or ESP.collectables
    if not any then ClearESP(); return end
    
    local root = GetRoot()
    
    -- Limpar inválidos
    for obj, hl in pairs(ESPHighlights) do
        if not obj or not obj.Parent then
            if hl then hl:Destroy() end
            ESPHighlights[obj] = nil
            if ESPBillboards[obj] then ESPBillboards[obj]:Destroy(); ESPBillboards[obj] = nil end
        end
    end
    
    -- ESP Players
    if ESP.players then
        for _, p in ipairs(Players:GetPlayers()) do
            if p ~= player and p.Character then
                local t = p.Character:FindFirstChild("Head") or p.Character:FindFirstChild("HumanoidRootPart")
                if t and not ESPHighlights[t] then
                    local hl = Instance.new("Highlight"); hl.FillColor = ESPColors.players
                    hl.FillTransparency = 0.5; hl.OutlineTransparency = 0.7; hl.Parent = t
                    ESPHighlights[t] = hl
                    local bill = Instance.new("BillboardGui"); bill.Size = UDim2.new(0, 200, 0, 40)
                    bill.StudsOffset = Vector3.new(0, 3, 0); bill.AlwaysOnTop = true
                    bill.Adornee = t; bill.Parent = t; ESPBillboards[t] = bill
                    local lbl = Instance.new("TextLabel", bill); lbl.Size = UDim2.new(1, 0, 1, 0)
                    lbl.BackgroundTransparency = 1; lbl.TextColor3 = Color3.new(1, 0, 0)
                    lbl.Font = Enum.Font.GothamBold; lbl.TextScaled = true
                end
                if root and ESPBillboards[t] then
                    local d = (t.Position - root.Position).Magnitude
                    local lbl = ESPBillboards[t]:FindFirstChildOfClass("TextLabel")
                    if lbl then lbl.Text = p.Name .. " [" .. math.floor(d) .. "m]" end
                end
            end
        end
    end
    
    -- ESP Tags + Names
    local cfgs = {
        {e = ESP.items, tags = {"QA_Item"}, names = {"wood", "scrap", "food", "bandage", "herb", "berry", "item"}, col = ESPColors.items},
        {e = ESP.mobs, tags = {"QA_NPC"}, names = {"wolf", "bear", "monster", "lobo", "urso", "monstro", "enemy"}, col = ESPColors.mobs},
        {e = ESP.collectables, tags = {"QA_Collectable"}, names = {"wood", "scrap", "food", "bandage", "herb", "berry"}, col = ESPColors.collectables}
    }
    
    for _, cfg in ipairs(cfgs) do
        if cfg.e then
            for _, tag in ipairs(cfg.tags) do
                pcall(function()
                    for _, obj in ipairs(CollectionService:GetTagged(tag)) do
                        local part = obj:FindFirstChildWhichIsA("BasePart") or (obj:IsA("BasePart") and obj)
                        if part and not ESPHighlights[part] then
                            local hl = Instance.new("Highlight"); hl.FillColor = cfg.col
                            hl.FillTransparency = 0.5; hl.Parent = part; ESPHighlights[part] = hl
                        end
                    end
                end)
            end
            for _, obj in ipairs(workspace:GetDescendants()) do
                local n = obj.Name:lower()
                for _, pat in ipairs(cfg.names) do
                    if n:find(pat) then
                        local part = obj:FindFirstChildWhichIsA("BasePart") or (obj:IsA("BasePart") and obj)
                        if part and not ESPHighlights[part] then
                            local hl = Instance.new("Highlight"); hl.FillColor = cfg.col
                            hl.FillTransparency = 0.5; hl.Parent = part; ESPHighlights[part] = hl
                        end; break
                    end
                end
            end
        end
    end
    
    -- ESP Crianças
    if ESP.children then
        for _, obj in ipairs(workspace:GetDescendants()) do
            local n = obj.Name:lower()
            if n:find("child") or n:find("lost") or n:find("crian") or n:find("menin") then
                local part = obj:FindFirstChildWhichIsA("BasePart") or (obj:IsA("BasePart") and obj)
                if part and not ESPHighlights[part] then
                    local hl = Instance.new("Highlight"); hl.FillColor = ESPColors.children
                    hl.FillTransparency = 0.5; hl.Parent = part; ESPHighlights[part] = hl
                end
            end
        end
    end
end

-- ============================================
-- FLY (MULTI-PLATAFORMA)
-- ============================================
local function UpdateFly()
    local root = GetRoot()
    if not root then return end
    if Fly then
        if not FlyBV then
            FlyBV = Instance.new("BodyVelocity"); FlyBV.MaxForce = Vector3.new(1e5, 1e5, 1e5)
            FlyBV.Velocity = Vector3.zero; FlyBV.Parent = root
        end
        local md = Vector3.zero
        if Platform.isPC then
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then md += camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then md -= camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then md -= camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then md += camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then md += Vector3.yAxis end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then md -= Vector3.yAxis end
        else
            local mv = UserInputService:GetMovementVector()
            if mv.Magnitude > 0 then md = camera.CFrame.LookVector * mv.Z + camera.CFrame.RightVector * mv.X end
            if UserInputService:IsKeyDown(Enum.KeyCode.ButtonR2) then md += Vector3.yAxis end
            if UserInputService:IsKeyDown(Enum.KeyCode.ButtonL2) then md -= Vector3.yAxis end
        end
        FlyBV.Velocity = md.Magnitude > 0 and md.Unit * FlySpeed or Vector3.new(0, FlyBV.Velocity.Y * 0.1, 0)
    elseif FlyBV then FlyBV:Destroy(); FlyBV = nil end
end

-- ============================================
-- NOCLIP + AUTO FARM + AUTO COLETA + BRING ALL
-- ============================================
local function UpdateNoclip()
    local c = GetChar()
    if Noclip and c then for _, p in ipairs(c:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide = false end end end
end

local function UpdateAutoFarm()
    if not AutoFarm then return end
    local root, hum = GetRoot(), GetHum()
    if not root or not hum then return end
    local target, closest = nil, 100
    pcall(function()
        for _, obj in ipairs(CollectionService:GetTagged("QA_NPC")) do
            local p = obj:FindFirstChildWhichIsA("BasePart")
            if p then local d = (root.Position - p.Position).Magnitude; if d < closest then closest = d; target = p end end
        end
    end)
    if not target then
        for _, obj in ipairs(workspace:GetDescendants()) do
            local n = obj.Name:lower()
            if n:find("wolf") or n:find("bear") or n:find("monster") then
                local p = obj:FindFirstChildWhichIsA("BasePart") or (obj:IsA("BasePart") and obj)
                if p then local d = (root.Position - p.Position).Magnitude; if d < closest then closest = d; target = p end end
            end
        end
    end
    if target then hum:MoveTo(target.Position) end
end

local function UpdateAutoCollect()
    if not AutoCollect then return end
    local root = GetRoot(); if not root then return end
    for _, tag in ipairs({"QA_Item", "QA_Collectable"}) do
        pcall(function()
            for _, obj in ipairs(CollectionService:GetTagged(tag)) do
                local p = obj:FindFirstChildWhichIsA("BasePart")
                if p and (root.Position - p.Position).Magnitude < 70 then
                    p.CFrame = root.CFrame + Vector3.new(math.random(-4, 4), 3, math.random(-4, 4))
                end
            end
        end)
    end
    for _, obj in ipairs(workspace:GetDescendants()) do
        local n = obj.Name:lower()
        if n:find("wood") or n:find("food") or n:find("bandage") or n:find("herb") then
            local p = obj:FindFirstChildWhichIsA("BasePart") or (obj:IsA("BasePart") and obj)
            if p and (root.Position - p.Position).Magnitude < 70 then
                p.CFrame = root.CFrame + Vector3.new(math.random(-4, 4), 3, math.random(-4, 4))
            end
        end
    end
end

local function DoBringAll()
    local root = GetRoot()
    local campfire = workspace:FindFirstChild("Campfire", true) or workspace:FindFirstChild("Fogueira", true)
    local target = (campfire and (campfire:FindFirstChildWhichIsA("BasePart") or campfire)) or root
    if not target then return end
    local tp = target.Position; local count = 0
    for _, obj in ipairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") or obj:IsA("Model") then
            local n = obj.Name:lower()
            if n:find("wood") or n:find("scrap") or n:find("food") or n:find("child") or n:find("bandage") or n:find("herb") then
                local p = obj:FindFirstChildWhichIsA("BasePart") or obj
                if p and p:IsA("BasePart") then
                    p.CFrame = CFrame.new(tp + Vector3.new(math.random(-15, 15), 5 + math.random(0, 5), math.random(-15, 15)))
                    count += 1
                end
            end
        end
    end
    Log("BringAll", count .. " itens")
end

-- ============================================
-- TELEPORTE
-- ============================================
local function TeleportTo(name)
    local root = GetRoot(); if not root then return end
    local found = nil
    local tl = workspace:FindFirstChild("TestLocations")
    if tl then found = tl:FindFirstChild(name) end
    if not found then
        local searches = {
            Campfire = {"Campfire", "Fogueira"}, Chest = {"Chest", "Baú", "bau"},
            Spawn = {"Spawn"}, BossRoom = {"BossRoom", "Boss"}, SecretArea = {"SecretArea", "Secret"}
        }
        local names = searches[name] or {name}
        for _, n in ipairs(names) do found = workspace:FindFirstChild(n, true); if found then break end end
    end
    if found then
        local part = found:FindFirstChildWhichIsA("BasePart") or (found:IsA("BasePart") and found)
        if part then root.CFrame = part.CFrame + Vector3.new(0, 5, 0); Log("Teleport", name) end
    end
end

-- ============================================
-- SPECTATOR
-- ============================================
local function StartSpectate(p)
    if Spectating then StopSpectate() end
    if p and p.Character then camera.CameraSubject = p.Character; Spectating = true; SpectateTarget = p.UserId end
end
local function StopSpectate()
    local c = GetChar(); if c then camera.CameraSubject = c end
    Spectating = false; SpectateTarget = nil
end

-- ============================================
-- UI NATIVA (OTIMIZADA DELTA)
-- ============================================
local sg = Instance.new("ScreenGui"); sg.Name = "QA_99Noites"; sg.ResetOnSpawn = false
sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
if Platform.isMobile then sg.IgnoreGuiInset = true end
sg.Parent = player:WaitForChild("PlayerGui")

-- Container Principal
local main = Instance.new("Frame", sg)
main.Name = "Main"
main.Size = Platform.isMobile and UDim2.new(0.95, 0, 0.9, 0) or UDim2.new(0, 400, 0, 550)
main.Position = Platform.isMobile and UDim2.new(0.025, 0, 0.05, 0) or UDim2.new(0.5, -200, 0.5, -275)
main.BackgroundColor3 = Color3.fromRGB(15, 15, 20); main.BorderSizePixel = 0; main.ClipsDescendants = true
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

-- Título
local tb = Instance.new("Frame", main); tb.Size = UDim2.new(1, 0, 0, cfg.buttonH * 0.8)
tb.BackgroundColor3 = Color3.fromRGB(25, 25, 30); tb.BorderSizePixel = 0
local tt = Instance.new("TextLabel", tb); tt.Size = UDim2.new(0.6, 0, 1, 0)
tt.Position = UDim2.new(0.05, 0, 0, 0); tt.Text = TL.title; tt.TextColor3 = Color3.new(1, 1, 1)
tt.Font = Enum.Font.GothamBold; tt.TextScaled = true; tt.BackgroundTransparency = 1
tt.TextXAlignment = Enum.TextXAlignment.Left

-- Botão Fechar
local cb = Instance.new("TextButton", tb)
cb.Size = UDim2.new(0, cfg.buttonH * 0.7, 0, cfg.buttonH * 0.7)
cb.Position = UDim2.new(1, -cfg.buttonH * 0.8, 0, 3)
cb.Text = "✕"; cb.TextColor3 = Color3.new(1, 1, 1)
cb.Font = Enum.Font.GothamBold; cb.TextSize = cfg.fontSize
cb.BackgroundColor3 = Color3.fromRGB(200, 50, 50); cb.BorderSizePixel = 0
Instance.new("UICorner", cb).CornerRadius = UDim.new(0, 6)

-- Botão Idioma
local lb = Instance.new("TextButton", tb)
lb.Size = UDim2.new(0, 45, 0, 22)
lb.Position = UDim2.new(1, -cfg.buttonH * 0.8 - 55, 0, cfg.buttonH * 0.15)
lb.Text = "🌐 PT"; lb.TextColor3 = Color3.new(1, 1, 1)
lb.Font = Enum.Font.Gotham; lb.TextSize = 10
lb.BackgroundColor3 = Col

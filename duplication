--[[
======================================================================================
MASTER BRAINROT TOOL PRO - ULTRA FIXED (Textes + Données corrigés)
======================================================================================
- Lecture des données depuis le modèle SOURCE (pas depuis UI fixe)
- BillboardGui qui NE s'agrandit PAS avec distance
- Textes parfaitement alignés comme l'original
======================================================================================
]]

local Players          = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local CoreGui          = game:GetService("CoreGui")
local StarterGui       = game:GetService("StarterGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LocalPlayer = Players.LocalPlayer
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

-- =======================================================================================
-- [ CONFIGURATION & ÉTAT DU SYSTÈME ]
-- =======================================================================================

local CONFIG = {
    Version         = "20.7-UltraFixed",
    MoneyMultiplier = 18.5,
    UIName          = "Brainrot_Master_Clean",
    ThemeColor      = Color3.fromRGB(0, 115, 207),
    BgColor         = Color3.fromRGB(35, 38, 45)
}

local State = {
    CurrentBrainrotName = "Inconnu",
    DupeCount           = 0,
    SelectedTradeCount  = 0,
    TargetSlotsCurrent  = 0,
    TargetSlotsMax      = 26,
    MySlotsCurrent      = 0,
    MySlotsMax          = 26,
    SimulatedTotal      = 0,
    
    TargetFakeUser      = "",
    TargetThumbnailId   = nil,
    ProofTarget         = nil,
    
    IsInventoryDupeOn   = false,
    IsTradeHijackOn     = false,
    IsOpModeOn          = false,
    IsLinkingProof      = false,
}

local Memory = {
    ClonesWorld       = {},
    ClonesUI          = {},
    OverheadGuis      = {},
    CashInterface     = {},
    TradeItemsCreated = {}
}

local Suffixes = {
    ["k"] = 1e3, ["m"] = 1e6, ["b"] = 1e9, ["t"] = 1e12, ["qa"] = 1e15, ["qi"] = 1e18
}

-- =======================================================================================
-- [ UTILITAIRES (MATHS & NOTIFICATIONS) ]
-- =======================================================================================

local function Notify(msg)
    print(string.format("[%s] [MASTER] %s", os.date("%H:%M:%S"), tostring(msg)))
    pcall(function()
        StarterGui:SetCore("SendNotification", {
            Title    = "Master Tool",
            Text     = tostring(msg),
            Duration = 3,
        })
    end)
end

local function ParseMoney(text)
    if type(text) ~= "string" then return 0 end
    local clean = string.lower(text):gsub("[%$/s,]", "")
    local num, suf = string.match(clean, "^([%d%.]+)([a-z]*)$")
    local val = tonumber(num) or 0
    if suf and Suffixes[suf] then val = val * Suffixes[suf] end
    return val
end

local function FormatMoney(num)
    if num >= 1e18 then return string.format("$%.1fQi", num / 1e18):gsub("%.0", "")
    elseif num >= 1e15 then return string.format("$%.1fQa", num / 1e15):gsub("%.0", "")
    elseif num >= 1e12 then return string.format("$%.2fT", num / 1e12)
    elseif num >= 1e9 then return string.format("$%.1fB", num / 1e9)
    elseif num >= 1e6 then return string.format("$%.1fM", num / 1e6)
    elseif num >= 1e3 then return string.format("$%.1fK", num / 1e3)
    else return "$" .. tostring(math.floor(num)) end
end

local function ParseSlots(text)
    if not text then return 0, 0 end
    local c, m = string.match(text, "(%d+)/(%d+)")
    return tonumber(c) or 0, tonumber(m) or 0
end

-- =======================================================================================
-- [ MOTEUR D'ANIMATION UNIVERSEL ]
-- =======================================================================================

local function GetAnimator(model)
    if not model then return nil end
    
    local humanoid = model:FindFirstChildOfClass("Humanoid")
    if humanoid then
        return humanoid:FindFirstChildOfClass("Animator")
            or Instance.new("Animator", humanoid)
    end
    
    local controller = model:FindFirstChildOfClass("AnimationController")
        or Instance.new("AnimationController", model)
    
    return controller:FindFirstChildOfClass("Animator")
        or Instance.new("Animator", controller)
end

local function ApplyAnimation(cloneModel, brainrotName, sourceModel)
    task.spawn(function()
        if not cloneModel then return end
        
        local hrp = cloneModel:FindFirstChild("HumanoidRootPart") or cloneModel.PrimaryPart
        if hrp then hrp.Anchored = true end
        for _, part in pairs(cloneModel:GetDescendants()) do
            if part:IsA("BasePart") and part ~= hrp then
                part.Anchored = false
            end
        end
        
        local animator = GetAnimator(cloneModel)
        if not animator then return end
        
        local animPlayed = false
        
        if sourceModel then
            local sourceAnimator = GetAnimator(sourceModel)
            if sourceAnimator then
                for _, track in ipairs(sourceAnimator:GetPlayingAnimationTracks()) do
                    if track.Animation then
                        local newAnim = Instance.new("Animation")
                        newAnim.AnimationId = track.Animation.AnimationId
                        local newTrack = animator:LoadAnimation(newAnim)
                        
                        newTrack.Priority = Enum.AnimationPriority.Action
                        newTrack.Looped = true
                        newTrack:Play(0.1)
                        
                        pcall(function() newTrack.TimePosition = track.TimePosition end)
                        animPlayed = true
                        
                        task.delay(0.2, function()
                            if newTrack and not newTrack.IsPlaying then
                                newTrack:Play()
                            end
                        end)
                    end
                end
            end
        end
        
        if not animPlayed and brainrotName and brainrotName ~= "" then
            local animFolder = ReplicatedStorage:FindFirstChild("Animations")
            if animFolder then
                local targetAnim = nil
                if animFolder:FindFirstChild("Animals") and animFolder.Animals:FindFirstChild(brainrotName) then
                    targetAnim = animFolder.Animals[brainrotName]:FindFirstChild("Idle")
                elseif animFolder:FindFirstChild("Traits") and animFolder.Traits:FindFirstChild(brainrotName) then
                    targetAnim = animFolder.Traits[brainrotName]:FindFirstChild("Idle")
                end
                
                if targetAnim then
                    local track = animator:LoadAnimation(targetAnim)
                    track.Priority = Enum.AnimationPriority.Action
                    track.Looped = true
                    track:Play(0.1)
                    
                    task.delay(0.2, function()
                        if track and not track.IsPlaying then
                            track:Play()
                        end
                    end)
                end
            end
        end
    end)
end

-- =======================================================================================
-- [ UI HELPER ]
-- =======================================================================================

local UIHelper = {}

function UIHelper:CreateLabel(name, text, color, parent, scaleY, strokeSize, font)
    local lbl = Instance.new("TextLabel")
    lbl.Name                   = name
    lbl.Text                   = text
    lbl.TextColor3             = color
    lbl.Size                   = UDim2.new(1, 0, scaleY, 0)
    lbl.BackgroundTransparency = 1
    lbl.Font                   = font or Enum.Font.GothamBold
    lbl.TextScaled             = true
    lbl.ZIndex                 = 60
    
    local stroke = Instance.new("UIStroke")
    stroke.Color           = Color3.new(0, 0, 0)
    stroke.Thickness       = strokeSize or 2.5
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
    stroke.Parent          = lbl
    
    lbl.Parent = parent
    return lbl
end

function UIHelper:ApplyCorner(instance, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius or 10)
    corner.Parent = instance
end

function UIHelper:CreateButton(text, color, parent)
    local btn = Instance.new("TextButton")
    btn.Size             = UDim2.new(1, 0, 0, 40)
    btn.BackgroundColor3 = color
    btn.Text             = text
    btn.TextColor3       = Color3.new(1, 1, 1)
    btn.Font             = Enum.Font.GothamBold
    btn.TextSize         = 14
    
    self:ApplyCorner(btn, 8)
    btn.Parent = parent
    return btn
end

local function CopyDecorations(source, target)
    if not source or not target then return end
    for _, child in ipairs(source:GetChildren()) do
        if child:IsA("ImageLabel") or child:IsA("UIGradient") then
            child:Clone().Parent = target
        end
    end
end

-- =======================================================================================
-- [ 🔧 EXTRACTION DES DONNÉES DEPUIS LE MODÈLE SOURCE ]
-- =======================================================================================

local function ExtractBrainrotData(sourceModel)
    local data = {
        Mut="", MutC=Color3.fromRGB(220, 80, 80), IsM=false,
        Name="Brainrot", NameC=Color3.fromRGB(235, 235, 235),
        Rar="Secret", RarC=Color3.fromRGB(220, 220, 220),
        Gen="$0/s", GenC=Color3.fromRGB(230, 230, 40),
        Price="$0", PriceC=Color3.fromRGB(220, 220, 220), IsP=false,
        MutNode=nil, NameNode=nil, RarNode=nil, GenNode=nil, PriceNode=nil
    }
    
    if not sourceModel then return data end
    
    -- 🔧 MÉTHODE 1 : Chercher BillboardGui/SurfaceGui attaché au modèle
    local uiSource = nil
    
    -- Chercher dans les descendants du modèle
    for _, descendant in ipairs(sourceModel:GetDescendants()) do
        if descendant:IsA("BillboardGui") or descendant:IsA("SurfaceGui") then
            if descendant:FindFirstChild("DisplayName", true) then
                uiSource = descendant
                break
            end
        end
    end
    
    -- Si pas trouvé, chercher dans workspace autour du modèle
    if not uiSource then
        local modelPos = sourceModel:GetPivot().Position
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
                local adornee = obj.Adornee or obj:FindFirstAncestorWhichIsA("BasePart")
                if adornee and (adornee.Position - modelPos).Magnitude < 20 then
                    if obj:FindFirstChild("DisplayName", true) then
                        uiSource = obj
                        break
                    end
                end
            end
        end
    end
    
    -- 🔧 EXTRACTION DES DONNÉES
    if uiSource then
        pcall(function()
            local mutationLabel = uiSource:FindFirstChild("Mutation", true)
            if mutationLabel and mutationLabel:IsA("TextLabel") then
                data.Mut = mutationLabel.Text
                data.MutC = mutationLabel.TextColor3
                data.IsM = mutationLabel.Visible
                data.MutNode = mutationLabel
            end
            
            local nameLabel = uiSource:FindFirstChild("DisplayName", true)
            if nameLabel and nameLabel:IsA("TextLabel") then
                data.Name = nameLabel.Text
                data.NameC = nameLabel.TextColor3
                data.NameNode = nameLabel
            end
            
            local rarityLabel = uiSource:FindFirstChild("Rarity", true)
            if rarityLabel and rarityLabel:IsA("TextLabel") then
                data.Rar = rarityLabel.Text
                data.RarC = rarityLabel.TextColor3
                data.RarNode = rarityLabel
            end
            
            local genLabel = uiSource:FindFirstChild("Generation", true)
            if genLabel and genLabel:IsA("TextLabel") then
                data.Gen = genLabel.Text
                data.GenC = genLabel.TextColor3
                data.GenNode = genLabel
            end
            
            local priceLabel = uiSource:FindFirstChild("Price", true)
            if priceLabel and priceLabel:IsA("TextLabel") then
                data.Price = priceLabel.Text
                data.PriceC = priceLabel.TextColor3
                data.IsP = priceLabel.Visible
                data.PriceNode = priceLabel
            end
        end)
    end
    
    return data
end

-- =======================================================================================
-- [ LOGIQUE DE DUPLICATION MONDE ]
-- =======================================================================================

local function GetPlayerBase()
    local plots = workspace:FindFirstChild("Plots")
    if not plots then return nil end
    
    local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    local bestPlot, minDist = nil, math.huge
    
    for _, plot in ipairs(plots:GetChildren()) do
        if plot:FindFirstChild("Model") and plot.Model:FindFirstChild("structure base home", true) then
            local p1 = plot:FindFirstChild("AnimalPodiums") and plot.AnimalPodiums:FindFirstChild("1")
            if hrp and p1 and p1:FindFirstChild("Base") and p1.Base:FindFirstChild("Spawn") then
                local dist = (p1.Base.Spawn:GetPivot().Position - hrp.Position).Magnitude
                if dist < minDist then
                    minDist = dist
                    bestPlot = plot
                end
            elseif not bestPlot then
                bestPlot = plot
            end
        end
    end
    return bestPlot
end

local function GenerateDupeOnPodium(podium, modelTemplate, data)
    local spawnPart = podium.Base.Spawn
    
    -- Clone 3D
    local clone = modelTemplate:Clone()
    clone.Parent = podium.Parent.Parent
    task.wait()
    
    clone:PivotTo(spawnPart:GetPivot())
    table.insert(Memory.ClonesWorld, clone)
    
    State.DupeCount = State.DupeCount + 1
    State.CurrentBrainrotName = data.Name
    
    ApplyAnimation(clone, data.Name, modelTemplate)
    
    -- 🔧 FIX CRITIQUE : BillboardGui qui NE s'agrandit PAS
    local att = spawnPart:FindFirstChild("Attachment") or Instance.new("Attachment", spawnPart)
    if att:FindFirstChild("AnimalOverhead") then att.AnimalOverhead:Destroy() end
    
    local overhead = Instance.new("BillboardGui")
    overhead.Name        = "AnimalOverhead"
    
    -- 🔧 CORRECTION : Taille en pixels (pas Scale) pour éviter agrandissement
    overhead.Size = UDim2.fromOffset(200, 150)
    
    -- 🔧 CORRECTION : Hauteur dynamique
    local heightOffset = clone:GetExtentsSize().Y + 1.5
    overhead.StudsOffset = Vector3.new(0, heightOffset - 1.2, 0)
    
    -- 🔧 CORRECTION : Configuration pour texte fixe
    overhead.AlwaysOnTop = true
    overhead.LightInfluence = 0
    overhead.MaxDistance = 150
    overhead.ResetOnSpawn = false
    
    overhead.Adornee     = att
    overhead.Parent      = att
    
    local layout = Instance.new("UIListLayout", overhead)
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    layout.VerticalAlignment   = Enum.VerticalAlignment.Bottom
    layout.SortOrder           = Enum.SortOrder.LayoutOrder
    layout.Padding = UDim.new(0, 0) -- ou 1 max
    
    -- 🔧 CORRECTION : Hauteurs en pixels absolus (pas Scale)
    if data.IsM and data.Mut ~= "" then 
        local l = Instance.new("TextLabel")
        l.Name = "1_Mut"
        l.Text = data.Mut
        l.TextColor3 = data.MutC
        l.Size = UDim2.new(1, 0, 0, 22)  -- HAUTEUR FIXE 22px
        l.BackgroundTransparency = 1
        l.Font = Enum.Font.GothamBold
        l.TextSize = 18
        l.LayoutOrder = 1
        
        local stroke = Instance.new("UIStroke")
        stroke.Color = Color3.new(0, 0, 0)
        stroke.Thickness = 2.0
        stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
        stroke.Parent = l
        
        l.Parent = overhead
        CopyDecorations(data.MutNode, l)
    end
    
    local nameLbl = Instance.new("TextLabel")
    nameLbl.Name = "2_Name"
    nameLbl.Text = data.Name
    nameLbl.TextColor3 = data.NameC
    nameLbl.Size = UDim2.new(1, 0, 0, 28)  -- HAUTEUR FIXE 28px
    nameLbl.BackgroundTransparency = 1
    nameLbl.Font = Enum.Font.GothamBlack
    nameLbl.TextSize = 24
    nameLbl.LayoutOrder = 2
    
    local nameStroke = Instance.new("UIStroke")
    nameStroke.Color = Color3.new(0, 0, 0)
    nameStroke.Thickness = 3.8
    nameStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
    nameStroke.Parent = nameLbl
    
    nameLbl.Parent = overhead
    CopyDecorations(data.NameNode, nameLbl)
    
    local rarLbl = Instance.new("TextLabel")
    rarLbl.Name = "3_Rar"
    rarLbl.Text = data.Rar
    rarLbl.TextColor3 = data.RarC
    rarLbl.Size = UDim2.new(1, 0, 0, 20)  -- HAUTEUR FIXE 20px
    rarLbl.BackgroundTransparency = 1
    rarLbl.Font = Enum.Font.GothamBold
    rarLbl.TextSize = 16
    rarLbl.LayoutOrder = 3
    
    local rarStroke = Instance.new("UIStroke")
    rarStroke.Color = Color3.new(0, 0, 0)
    rarStroke.Thickness = 2.0
    rarStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
    rarStroke.Parent = rarLbl
    
    rarLbl.Parent = overhead
    CopyDecorations(data.RarNode, rarLbl)
    
    local genLbl = Instance.new("TextLabel")
    genLbl.Name = "4_Gen"
    genLbl.Text = data.Gen
    genLbl.TextColor3 = data.GenC
    genLbl.Size = UDim2.new(1, 0, 0, 30)  -- HAUTEUR FIXE 30px
    genLbl.BackgroundTransparency = 1
    genLbl.Font = Enum.Font.GothamBlack
    genLbl.TextSize = 26
    genLbl.LayoutOrder = 4
    
    local genStroke = Instance.new("UIStroke")
    genStroke.Color = Color3.new(0, 0, 0)
    genStroke.Thickness = 3.0
    genStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
    genStroke.Parent = genLbl
    
    genLbl.Parent = overhead
    CopyDecorations(data.GenNode, genLbl)
    
    if data.IsP and data.Price ~= "" and data.Price ~= "$0" then 
        local pLbl = Instance.new("TextLabel")
        pLbl.Name = "5_Price"
        pLbl.Text = data.Price
        pLbl.TextColor3 = data.PriceC
        pLbl.Size = UDim2.new(1, 0, 0, 22)  -- HAUTEUR FIXE 22px
        pLbl.BackgroundTransparency = 1
        pLbl.Font = Enum.Font.GothamBold
        pLbl.TextSize = 18
        pLbl.LayoutOrder = 5
        
        local priceStroke = Instance.new("UIStroke")
        priceStroke.Color = Color3.new(0, 0, 0)
        priceStroke.Thickness = 2.0
        priceStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
        priceStroke.Parent = pLbl
        
        pLbl.Parent = overhead
        CopyDecorations(data.PriceNode, pLbl)
    end
    
    table.insert(Memory.OverheadGuis, overhead)
    
    -- Cash Pad
    local pMain = podium:FindFirstChild("Claim") and podium.Claim:FindFirstChild("Main")
    if pMain then
        for _, v in ipairs(podium.Claim.Main:GetChildren()) do
            if v:IsA("BillboardGui") then v:Destroy() end
        end
        
        local cashPad = Instance.new("BillboardGui")
        cashPad.Name        = "CashPad"
        cashPad.Size        = UDim2.new(4.5, 0, 2.0, 0)
        cashPad.StudsOffset = Vector3.new(0, 1.8, 0)
        cashPad.AlwaysOnTop = false
        cashPad.Adornee     = pMain
        
        local cLayout = Instance.new("UIListLayout", cashPad)
        cLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
        cLayout.VerticalAlignment   = Enum.VerticalAlignment.Bottom
        cLayout.SortOrder           = Enum.SortOrder.LayoutOrder
        
        UIHelper:CreateLabel("1_Title", "Récupérer", Color3.fromRGB(255, 255, 255), cashPad, 0.40, 2.5, Enum.Font.GothamBlack).LayoutOrder = 1
        local moneyTxt = UIHelper:CreateLabel("2_Amt", "$0", Color3.fromRGB(97, 255, 25), cashPad, 0.50, 3.0, Enum.Font.GothamBlack)
        moneyTxt.LayoutOrder = 2
        
        cashPad.Parent = pMain
        table.insert(Memory.CashInterface, cashPad)
        
        local genAmount = ParseMoney(data.Gen) * CONFIG.MoneyMultiplier
        local currentFakeCash = 0
        local isPaused = false
        
        pMain.Touched:Connect(function(hit)
            local char = hit.Parent
            if char and char:FindFirstChild("Humanoid") and char.Name == LocalPlayer.Name then
                if not isPaused and currentFakeCash > 0 then
                    isPaused = true
                    currentFakeCash = 0
                    moneyTxt.Text = FormatMoney(currentFakeCash)
                    task.wait(1)
                    isPaused = false
                end
            end
        end)
        
        task.spawn(function()
            while task.wait(1) do
                if not cashPad.Parent or not podium.Parent then break end
                if not isPaused then
                    currentFakeCash = currentFakeCash + genAmount
                    moneyTxt.Text = FormatMoney(currentFakeCash)
                    State.SimulatedTotal = State.SimulatedTotal + genAmount
                end
            end
        end)
    end
end

local function ExecuteWorldDupe()
    local base = GetPlayerBase()
    if not base then return Notify("❌ Erreur: Base introuvable.") end
    
    local podiums = base:FindFirstChild("AnimalPodiums")
    local p1 = podiums and podiums:FindFirstChild("1")
    if not p1 or not p1:FindFirstChild("Base") or not p1.Base:FindFirstChild("Spawn") then 
        return Notify("❌ Erreur: Podium 1 introuvable.") 
    end
    
    local spawnPos1 = p1.Base.Spawn:GetPivot().Position
    local sourceAnimal = nil
    
    for _, child in ipairs(base:GetChildren()) do
        if child:IsA("Model") and child.Name ~= "Model" and child.Name ~= "AnimalPodiums" then
            if (child:GetPivot().Position - spawnPos1).Magnitude < 15 then 
                sourceAnimal = child 
                break 
            end
        end
    end
    if not sourceAnimal then return Notify("⚠️ Aucun Brainrot trouvé sur le Podium 1.") end
    
    local maxP = 0
    for _, p in ipairs(podiums:GetChildren()) do
        local n = tonumber(p.Name)
        if n and n > maxP then maxP = n end
    end
    
    local nextEmpty = nil
    for i = 2, maxP do 
        local p = podiums:FindFirstChild(tostring(i))
        if p and p:FindFirstChild("Base") and p.Base:FindFirstChild("Spawn") then
            local pos = p.Base.Spawn:GetPivot().Position
            local occ = false
            for _, m in ipairs(base:GetChildren()) do
                if m:IsA("Model") and m.Name ~= "Model" and m.Name ~= "AnimalPodiums" then
                    if (m:GetPivot().Position - pos).Magnitude < 5 then occ = true break end
                end
            end
            if not occ then nextEmpty = p; break end
        end
    end
    
    if not nextEmpty then return Notify("⚠️ Plus aucun podium vide disponible.") end
    
    -- 🔧 EXTRACTION DES VRAIES DONNÉES DEPUIS LE MODÈLE
    local data = ExtractBrainrotData(sourceAnimal)
    
    GenerateDupeOnPodium(nextEmpty, sourceAnimal, data)
    Notify("✅ Succès: Cloné " .. data.Name .. " sur le podium " .. nextEmpty.Name .. " !")
end

-- =======================================================================================
-- [ LOGIQUE DE TRADE ET NETTOYAGE ]
-- =======================================================================================

local function SyncTradeMenu()
    if not State.IsTradeHijackOn or State.CurrentBrainrotName == "Inconnu" then return end
    
    pcall(function()
        local tradeUI = PlayerGui:FindFirstChild("TradeLiveTrade")
        if not (tradeUI and tradeUI.TradeLiveTrade.Visible) then return end
        
        local yourScroll = tradeUI.TradeLiveTrade.Your:FindFirstChild("ScrollingFrame")
        if not yourScroll then return end
        
        local validDupes = {}
        for _, item in ipairs(yourScroll:GetChildren()) do
            if item.Name:match("AutoDupeTrade_") or item.Name:match("ProofClone_") then
                table.insert(validDupes, item)
            end
        end
        Memory.TradeItemsCreated = validDupes
        
        local sourceItem = nil
        for _, item in ipairs(yourScroll:GetChildren()) do
            if item:IsA("Frame") and not item.Name:match("AutoDupeTrade_") and not item.Name:match("ProofClone_") then
                local title = item:FindFirstChild("Title", true)
                if title and title:IsA("TextLabel") and string.find(string.lower(title.Text), string.lower(State.CurrentBrainrotName), 1, true) then
                    sourceItem = item
                    break
                end
            end
        end
        
        if sourceItem and #Memory.TradeItemsCreated < State.DupeCount then
            for i = 1, (State.DupeCount - #Memory.TradeItemsCreated) do
                local dupe = sourceItem:Clone()
                dupe.Parent = yourScroll
                dupe.Name = "AutoDupeTrade_" .. tostring(os.time()) .. "_" .. tostring(i)
                table.insert(Memory.TradeItemsCreated, dupe)
                
                local spacer = dupe:FindFirstChild("Spacer", true)
                if spacer and spacer:IsA("GuiButton") then
                    local isSelected = false
                    local stroke = spacer:FindFirstChildOfClass("UIStroke") or Instance.new("UIStroke", spacer)
                    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
                    stroke.Thickness = 0
                    local origBg, origTr = spacer.BackgroundColor3, spacer.BackgroundTransparency
                    
                    spacer.MouseButton1Click:Connect(function()
                        if not isSelected then
                            if State.TargetSlotsCurrent + State.SelectedTradeCount >= State.TargetSlotsMax then return end
                            isSelected = true; stroke.Color = Color3.fromRGB(0, 255, 0); stroke.Thickness = 3
                            spacer.BackgroundColor3 = Color3.fromRGB(15, 60, 15); spacer.BackgroundTransparency = 0.4
                            State.SelectedTradeCount = State.SelectedTradeCount + 1
                        else
                            isSelected = false; stroke.Thickness = 0; spacer.BackgroundColor3 = origBg; spacer.BackgroundTransparency = origTr
                            State.SelectedTradeCount = State.SelectedTradeCount - 1
                        end
                    end)
                end
                
                local cVp = dupe:FindFirstChildWhichIsA("ViewportFrame", true)
                if cVp then
                    local worldModel = cVp:FindFirstChildOfClass("WorldModel")
                    if worldModel then
                        local cModel = worldModel:FindFirstChildWhichIsA("Model")
                        if cModel then
                            ApplyAnimation(cModel, State.CurrentBrainrotName, nil)
                        end
                    end
                end
            end
        end
        
        for _, item in ipairs(yourScroll:GetChildren()) do
            if item:IsA("Frame") and not item.Name:match("AutoDupeTrade_") and not item.Name:match("ProofClone_") then
                local spacer = item:FindFirstChild("Spacer", true)
                if spacer and spacer:IsA("GuiButton") and not spacer:GetAttribute("MasterHookedOrig") then
                    spacer:SetAttribute("MasterHookedOrig", true)
                    local isSelectedOrig = false
                    spacer.MouseButton1Click:Connect(function()
                        if not isSelectedOrig then
                            if State.TargetSlotsCurrent + State.SelectedTradeCount >= State.TargetSlotsMax then return end
                            isSelectedOrig = true; State.SelectedTradeCount = State.SelectedTradeCount + 1
                        else
                            isSelectedOrig = false; State.SelectedTradeCount = State.SelectedTradeCount - 1
                        end
                    end)
                end
            end
        end
    end)
end

local function PerformReset()
    for _, cat in pairs({Memory.ClonesWorld, Memory.ClonesUI, Memory.OverheadGuis, Memory.CashInterface, Memory.TradeItemsCreated}) do
        for _, obj in pairs(cat) do if obj and typeof(obj) == "Instance" then obj:Destroy() end end
    end
    Memory.ClonesWorld       = {}
    Memory.ClonesUI          = {}
    Memory.OverheadGuis      = {}
    Memory.CashInterface     = {}
    Memory.TradeItemsCreated = {}
    
    State.DupeCount          = 0
    State.SimulatedTotal     = 0
    State.IsTradeHijackOn    = false
    State.SelectedTradeCount = 0
end

local function ShowSellPopup()
    if CoreGui:FindFirstChild("SellPopupUI") then return end
    
    local popupGui = Instance.new("ScreenGui")
    popupGui.Name = "SellPopupUI"
    popupGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    pcall(function() popupGui.Parent = CoreGui end)
    if not popupGui.Parent then popupGui.Parent = PlayerGui end
    
    local overlay = Instance.new("TextButton", popupGui)
    overlay.Size = UDim2.new(1, 0, 1, 0)
    overlay.BackgroundColor3 = Color3.new(0, 0, 0)
    overlay.BackgroundTransparency = 0.5
    overlay.Text = ""
    
    local box = Instance.new("Frame", popupGui)
    box.Size = UDim2.new(0, 480, 0, 200)
    box.Position = UDim2.new(0.5, -240, 0.5, -100)
    box.BackgroundColor3 = Color3.fromRGB(45, 55, 65)
    box.BackgroundTransparency = 0.15
    UIHelper:ApplyCorner(box, 10)
    
    local titleLbl = Instance.new("TextLabel", box)
    titleLbl.Size = UDim2.new(1, -40, 0, 80)
    titleLbl.Position = UDim2.new(0, 20, 0, 25)
    titleLbl.BackgroundTransparency = 1
    titleLbl.Text = "Do you really want to sell all your duplicated brainrots?"
    titleLbl.TextColor3 = Color3.new(1, 1, 1)
    titleLbl.Font = Enum.Font.GothamBold
    titlelbl.TextScaled = false
    lbl.TextSize = 18 -- ou 16 / 20 selon le texte
    titleLbl.TextWrapped = true
    Instance.new("UIStroke", titleLbl).Thickness = 2
    
    local closeBtn = Instance.new("TextButton", box)
    closeBtn.Size = UDim2.new(0, 30, 0, 30)
    closeBtn.Position = UDim2.new(1, -15, 0, -15)
    closeBtn.BackgroundColor3 = Color3.fromRGB(150, 15, 15)
    closeBtn.Text = "X"
    closeBtn.TextColor3 = Color3.new(1, 1, 1)
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.TextSize = 18
    UIHelper:ApplyCorner(closeBtn, 5)
    Instance.new("UIStroke", closeBtn).Thickness = 2
    
    local ouiBtn = Instance.new("TextButton", box)
    ouiBtn.Size = UDim2.new(0.4, 0, 0, 50)
    ouiBtn.Position = UDim2.new(0.06, 0, 1, -70)
    ouiBtn.BackgroundColor3 = Color3.fromRGB(11, 138, 36)
    ouiBtn.Text = "Oui"
    ouiBtn.TextColor3 = Color3.new(1, 1, 1)
    ouiBtn.Font = Enum.Font.GothamBold
    ouiBtn.TextSize = 24
    UIHelper:ApplyCorner(ouiBtn, 5)
    Instance.new("UIStroke", ouiBtn).Thickness = 2
    
    local nonBtn = Instance.new("TextButton", box)
    nonBtn.Size = UDim2.new(0.4, 0, 0, 50)
    nonBtn.Position = UDim2.new(0.54, 0, 1, -70)
    nonBtn.BackgroundColor3 = Color3.fromRGB(138, 11, 11)
    nonBtn.Text = "Non"
    nonBtn.TextColor3 = Color3.new(1, 1, 1)
    nonBtn.Font = Enum.Font.GothamBold
    nonBtn.TextSize = 24
    UIHelper:ApplyCorner(nonBtn, 5)
    Instance.new("UIStroke", nonBtn).Thickness = 2
    
    local function CloseUI() popupGui:Destroy() end
    closeBtn.MouseButton1Click:Connect(CloseUI)
    nonBtn.MouseButton1Click:Connect(CloseUI)
    ouiBtn.MouseButton1Click:Connect(function() PerformReset() CloseUI() end)
end

-- =======================================================================================
-- [ CRÉATION DE L'UI PRINCIPALE ]
-- =======================================================================================

pcall(function() if CoreGui:FindFirstChild(CONFIG.UIName) then CoreGui[CONFIG.UIName]:Destroy() end end)

local sg = Instance.new("ScreenGui")
sg.Name = CONFIG.UIName
pcall(function() sg.Parent = CoreGui end)
if not sg.Parent then sg.Parent = PlayerGui end

local main = Instance.new("Frame", sg)
main.Size = UDim2.new(0, 420, 0, 600)
main.Position = UDim2.new(0, 20, 0.5, -300)
main.BackgroundColor3 = CONFIG.BgColor
main.Active = true
main.Draggable = true
UIHelper:ApplyCorner(main, 12)

local stroke = Instance.new("UIStroke", main)
stroke.Color = Color3.fromRGB(70, 70, 80)
stroke.Thickness = 2

local header = Instance.new("Frame", main)
header.Size = UDim2.new(1, 0, 0, 60)
header.BackgroundColor3 = CONFIG.ThemeColor
UIHelper:ApplyCorner(header, 12)

local hFlat = Instance.new("Frame", header)
hFlat.Size = UDim2.new(1, 0, 0, 15)
hFlat.Position = UDim2.new(0, 0, 1, -15)
hFlat.BackgroundColor3 = CONFIG.ThemeColor
hFlat.BorderSizePixel = 0

local title = UIHelper:CreateLabel("T", "BRAINROT MASTER " .. CONFIG.Version, Color3.new(1,1,1), header, 0.8, 0.1)
title.Position = UDim2.new(0,0,0,5)

local content = Instance.new("ScrollingFrame", main)
content.Size = UDim2.new(1, -30, 1, -80)
content.Position = UDim2.new(0, 15, 0, 70)
content.BackgroundTransparency = 1
content.ScrollBarThickness = 2
content.CanvasSize = UDim2.new(0,0,0,0)
content.AutomaticCanvasSize = Enum.AutomaticSize.Y

local layout = Instance.new("UIListLayout", content)
layout.Padding = UDim.new(0, 12)
layout.SortOrder = Enum.SortOrder.LayoutOrder

local dupeUIBtn = UIHelper:CreateButton("DUPLICATION INVENTAIRE : OFF", Color3.fromRGB(60, 65, 75), content)
dupeUIBtn.LayoutOrder = 1

local tradeFrame = Instance.new("Frame", content)
tradeFrame.Size = UDim2.new(1, 0, 0, 270)
tradeFrame.BackgroundColor3 = Color3.fromRGB(28, 30, 35)
tradeFrame.LayoutOrder = 2
UIHelper:ApplyCorner(tradeFrame, 10)

local tsTitle = UIHelper:CreateLabel("TS", "CONFIG TRADE & ADD PROOF", Color3.fromRGB(150, 150, 160), tradeFrame, 0.1, 0.1)
tsTitle.Position = UDim2.new(0,10,0,5)

local tsUser = Instance.new("TextBox", tradeFrame)
tsUser.Size = UDim2.new(1, -20, 0, 38)
tsUser.Position = UDim2.new(0, 10, 0, 35)
tsUser.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
tsUser.PlaceholderText = "Pseudo ou Clic 'COPIER'"
tsUser.TextColor3 = Color3.new(1,1,1)
tsUser.Font = Enum.Font.Gotham
UIHelper:ApplyCorner(tsUser, 6)

local copyPseudoBtn = UIHelper:CreateButton("📋 COPIER INFOS TRADE", Color3.fromRGB(0, 150, 255), tradeFrame)
copyPseudoBtn.Size = UDim2.new(1, -20, 0, 35)
copyPseudoBtn.Position = UDim2.new(0, 10, 0, 80)

local tsApply = UIHelper:CreateButton("ACTIVER SYNC", Color3.fromRGB(0, 160, 80), tradeFrame)
tsApply.Size = UDim2.new(0.5, -15, 0, 40)
tsApply.Position = UDim2.new(0, 10, 0, 125)

local opToggle = UIHelper:CreateButton("MODE OP : OFF", Color3.fromRGB(60, 65, 70), tradeFrame)
opToggle.Size = UDim2.new(0.5, -15, 0, 40)
opToggle.Position = UDim2.new(0.5, 5, 0, 125)

local linkProofBtn = UIHelper:CreateButton("🔗 LINK PROOF : OFF", Color3.fromRGB(60, 65, 75), tradeFrame)
linkProofBtn.Size = UDim2.new(0.5, -15, 0, 40)
linkProofBtn.Position = UDim2.new(0, 10, 0, 175)

local addProofBtn = UIHelper:CreateButton("➕ ADD PROOF CLONE", Color3.fromRGB(180, 100, 0), tradeFrame)
addProofBtn.Size = UDim2.new(0.5, -15, 0, 40)
addProofBtn.Position = UDim2.new(0.5, 5, 0, 175)

local syncStatus = UIHelper:CreateLabel("SS", "Preuve Ciblée : Aucune", Color3.fromRGB(200, 200, 200), tradeFrame, 0.08, 0.1)
syncStatus.Position = UDim2.new(0,10,0,230)

local resetFrame = Instance.new("Frame", content)
resetFrame.Size = UDim2.new(1, 0, 0, 45)
resetFrame.BackgroundTransparency = 1
resetFrame.LayoutOrder = 3

local clearBtn = UIHelper:CreateButton("💥 CLEAR ALL", Color3.fromRGB(120, 120, 130), resetFrame)
clearBtn.Size = UDim2.new(0.5, -5, 1, 0)

local sellBtn = UIHelper:CreateButton("💰 SELL ALL", Color3.fromRGB(180, 50, 50), resetFrame)
sellBtn.Size = UDim2.new(0.5, -5, 1, 0)
sellBtn.Position = UDim2.new(0.5, 5, 0, 0)

local statsBox = Instance.new("Frame", content)
statsBox.Size = UDim2.new(1, 0, 0, 90)
statsBox.BackgroundTransparency = 1
statsBox.LayoutOrder = 4

local s1 = UIHelper:CreateLabel("S1", "Clones mondiaux : 0", Color3.new(1,1,1), statsBox, 0.3, 0.1)
local s2 = UIHelper:CreateLabel("S2", "Argent simulé : $0", Color3.fromRGB(0, 255, 100), statsBox, 0.3, 0.1)
s2.Position = UDim2.new(0,0,0,30)

-- =======================================================================================
-- [ CONNEXIONS ]
-- =======================================================================================

dupeUIBtn.MouseButton1Click:Connect(function()
    State.IsInventoryDupeOn = not State.IsInventoryDupeOn
    dupeUIBtn.Text = State.IsInventoryDupeOn and "DUPLICATION INVENTAIRE : ON" or "DUPLICATION INVENTAIRE : OFF"
    dupeUIBtn.BackgroundColor3 = State.IsInventoryDupeOn and Color3.fromRGB(0, 180, 100) or Color3.fromRGB(60, 65, 75)
end)

linkProofBtn.MouseButton1Click:Connect(function()
    State.IsLinkingProof = not State.IsLinkingProof
    linkProofBtn.Text = State.IsLinkingProof and "🔗 LINK PROOF : ON" or "🔗 LINK PROOF : OFF"
    linkProofBtn.BackgroundColor3 = State.IsLinkingProof and Color3.fromRGB(0, 180, 100) or Color3.fromRGB(60, 65, 75)
    if not State.IsLinkingProof then State.ProofTarget = nil end
end)

addProofBtn.MouseButton1Click:Connect(function()
    if State.ProofTarget and State.ProofTarget.Parent then
        local clone = State.ProofTarget:Clone()
        clone.Name = "ProofClone_" .. tostring(os.time())
        clone.Parent = State.ProofTarget.Parent
        
        local spacer = clone:FindFirstChild("Spacer", true)
        if spacer and spacer:IsA("GuiButton") then
            local isSelected = false
            local strk = spacer:FindFirstChildOfClass("UIStroke") or Instance.new("UIStroke", spacer)
            strk.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
            strk.Thickness = 0
            local origBgColor, origTrans = spacer.BackgroundColor3, spacer.BackgroundTransparency
            
            spacer.MouseButton1Click:Connect(function()
                if not isSelected then
                    isSelected = true
                    strk.Color = Color3.fromRGB(0, 255, 0)
                    strk.Thickness = 3
                    spacer.BackgroundColor3 = Color3.fromRGB(15, 60, 15)
                    spacer.BackgroundTransparency = 0.4
                    State.SelectedTradeCount = State.SelectedTradeCount + 1
                else
                    isSelected = false
                    strk.Thickness = 0
                    spacer.BackgroundColor3 = origBgColor
                    spacer.BackgroundTransparency = origTrans
                    State.SelectedTradeCount = State.SelectedTradeCount - 1
                end
            end)
        end
        
        local cVp = clone:FindFirstChildWhichIsA("ViewportFrame", true)
        if cVp then
            local worldModel = cVp:FindFirstChildOfClass("WorldModel")
            if worldModel then
                local titleLbl = clone:FindFirstChild("Title", true)
                local bName = titleLbl and titleLbl.Text or ""
                local cModel = worldModel:FindFirstChildWhichIsA("Model")
                if cModel then
                    ApplyAnimation(cModel, bName, nil)
                end
            end
        end
        
        table.insert(Memory.TradeItemsCreated, clone)
        addProofBtn.Text = "✅ AJOUTÉ !"
        task.delay(1, function() addProofBtn.Text = "➕ ADD PROOF CLONE" end)
    else
        addProofBtn.Text = "❌ RIEN LINKÉ"
        task.delay(1, function() addProofBtn.Text = "➕ ADD PROOF CLONE" end)
    end
end)

copyPseudoBtn.MouseButton1Click:Connect(function()
    pcall(function()
        local tUI = PlayerGui:FindFirstChild("TradeLiveTrade")
        if tUI and tUI.TradeLiveTrade.Visible then
            local other = tUI.TradeLiveTrade.Other
            local your  = tUI.TradeLiveTrade.Your
            
            if other:FindFirstChild("Username") then
                local rawName = other.Username.Text
                local clean = string.match(rawName, "@(.-)'s Offer") or string.match(rawName, "@(.-)$")
                if clean then tsUser.Text = clean end
            end
            
            if other:FindFirstChild("BaseSlots") then State.TargetSlotsCurrent, State.TargetSlotsMax = ParseSlots(other.BaseSlots.Text) end
            if your:FindFirstChild("BaseSlots") then State.MySlotsCurrent, State.MySlotsMax = ParseSlots(your.BaseSlots.Text) end
            
            copyPseudoBtn.Text = "✅ INFOS COPIÉES !"
            copyPseudoBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 100)
            task.delay(1.5, function() copyPseudoBtn.Text = "📋 COPIER INFOS TRADE"; copyPseudoBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 255) end)
        end
    end)
end)

tsApply.MouseButton1Click:Connect(function()
    if tsUser.Text == "" then return end
    State.TargetFakeUser = tsUser.Text
    if State.TargetSlotsMax == 0 then
        State.TargetSlotsCurrent, State.TargetSlotsMax = 0, 26
        State.MySlotsCurrent, State.MySlotsMax = 0, 26
    end
    State.SelectedTradeCount = 0
    State.IsTradeHijackOn = true
    task.spawn(function()
        local s, uid = pcall(function() return Players:GetUserIdFromNameAsync(State.TargetFakeUser) end)
        if s and uid then State.TargetThumbnailId = Players:GetUserThumbnailAsync(uid, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48) end
    end)
    tsApply.Text = "VERROUILLÉ !"
    task.delay(1.5, function() tsApply.Text = "ACTIVER SYNC" end)
end)

opToggle.MouseButton1Click:Connect(function()
    State.IsOpModeOn = not State.IsOpModeOn
    opToggle.Text = State.IsOpModeOn and "MODE OP : ON" or "MODE OP : OFF"
    opToggle.BackgroundColor3 = State.IsOpModeOn and Color3.fromRGB(150, 110, 0) or Color3.fromRGB(60, 65, 70)
end)

clearBtn.MouseButton1Click:Connect(function()
    PerformReset()
    clearBtn.Text = "NETTOYÉ !"
    task.delay(1, function() clearBtn.Text = "💥 CLEAR ALL" end)
end)

sellBtn.MouseButton1Click:Connect(function()
    if State.DupeCount > 0 or #Memory.TradeItemsCreated > 0 then
        ShowSellPopup()
    else
        sellBtn.Text = "❌ RIEN À VENDRE"
        task.delay(1, function() sellBtn.Text = "💰 SELL ALL" end)
    end
end)

RunService.RenderStepped:Connect(function()
    s1.Text = "Clones mondiaux : " .. State.DupeCount
    s2.Text = "Argent simulé : " .. FormatMoney(State.SimulatedTotal)
    syncStatus.Text = "Preuve Ciblée : " .. (State.ProofTarget and (State.ProofTarget:FindFirstChild("Title", true) and State.ProofTarget:FindFirstChild("Title", true).Text or State.ProofTarget.Name) or "Aucune")
    
    if State.IsTradeHijackOn then
        pcall(function()
            local tUI = PlayerGui:FindFirstChild("TradeLiveTrade")
            if tUI and tUI.TradeLiveTrade.Visible then
                local other, your = tUI.TradeLiveTrade.Other, tUI.TradeLiveTrade.Your
                if other:FindFirstChild("Username") then other.Username.Text = "@" .. State.TargetFakeUser .. "'s Offer" end
                if State.TargetThumbnailId and other:FindFirstChild("PlayerImage") and other.PlayerImage:FindFirstChild("Headshot") then 
                    other.PlayerImage.Headshot.Image = State.TargetThumbnailId 
                end
                
                if other:FindFirstChild("BaseSlots") then
                    local targetScore = State.TargetSlotsCurrent + State.SelectedTradeCount
                    if targetScore > State.TargetSlotsMax then targetScore = State.TargetSlotsMax end
                    other.BaseSlots.Text = tostring(targetScore) .. "/" .. tostring(State.TargetSlotsMax)
                end
                if your:FindFirstChild("BaseSlots") then
                    local myScore = State.MySlotsCurrent + State.DupeCount + #Memory.TradeItemsCreated - State.SelectedTradeCount
                    if myScore < 0 then myScore = 0 end 
                    your.BaseSlots.Text = tostring(myScore) .. "/" .. tostring(State.MySlotsMax)
                end
            end
        end)
    end
    SyncTradeMenu()
end)

UserInputService.InputBegan:Connect(function(i, gp)
    if i.KeyCode == Enum.KeyCode.L and not gp then
        ExecuteWorldDupe()
    elseif i.UserInputType == Enum.UserInputType.MouseButton1 then
        local pos = UserInputService:GetMouseLocation()
        local objs = PlayerGui:GetGuiObjectsAtPosition(pos.X, pos.Y)
        
        for _, obj in ipairs(objs) do
            local item = nil
            local cur = obj
            while cur and cur.Parent do 
                if cur.Parent:IsA("ScrollingFrame") then item = cur break end 
                cur = cur.Parent 
            end
            
            if item and item:FindFirstChild("ViewportFrame", true) then
                if State.IsLinkingProof and item:FindFirstAncestor("TradeLiveTrade") then
                    State.ProofTarget = item
                    State.IsLinkingProof = false
                    linkProofBtn.Text = "🔗 LINK PROOF : OFF"
                    linkProofBtn.BackgroundColor3 = Color3.fromRGB(60, 65, 75)
                    break
                elseif State.IsInventoryDupeOn and not item:FindFirstAncestor("TradeLiveTrade") then
                    local clone = item:Clone()
                    clone.Parent = item.Parent
                    clone.Name = item.Name .. "_Dupe"
                    table.insert(Memory.ClonesUI, clone)
                    
                    local cVp = clone:FindFirstChildWhichIsA("ViewportFrame", true)
                    if cVp then
                        local worldModel = cVp:FindFirstChildOfClass("WorldModel")
                        if worldModel then
                            local titleLbl = clone:FindFirstChild("Title", true)
                            local bName = titleLbl and titleLbl.Text or ""
                            local cModel = worldModel:FindFirstChildWhichIsA("Model")
                            if cModel then
                                ApplyAnimation(cModel, bName, nil)
                            end
                        end
                    end
                    break
                end
            end
        end
    end
end)

Notify("✅ v20.7-UltraFixed chargé ! Textes fixes + Vraies données !")

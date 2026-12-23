--[[ War Tycoon Hub | Project Real | Full Single-File Build ]]

local Players      = game:GetService("Players")
local RunService   = game:GetService("RunService")
local UserInput    = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting     = game:GetService("Lighting")
local Workspace    = game:GetService("Workspace")
local HttpService  = game:GetService("HttpService")
local SoundService = game:GetService("SoundService")
local Camera       = Workspace.CurrentCamera
local LocalPlayer  = Players.LocalPlayer
local PlaceId      = game.PlaceId

local State = {
    Speed = 16, Jump = 50, Fly = false, FlySpeed = 60,
    NoFall = false, BunnyHop = false, Noclip = false,
    InfOxygen = false, FastRevive = false, Spinbot = false,
    TpMode = "Instant", TpDelay = 0.15,

    RapidFire = false, NoRecoil = false, NoSpread = false,
    InfAmmo = false, InstantReload = false, TriggerBot = false, TriggerRange = 25,
    HitboxExpander = false, HitboxSize = 10,
    SilentAim = false, SilentFov = 250,
    AimbotPart = "Head", VisibleCheck = true,
    AimbotLegit = false, LegitSmooth = 0.12, AimbotRage = false,

    AutoCash = false, AutoOil = false, AutoParts = false,
    AutoBuild = false, AutoCapture = false, FarmTeleport = true, FarmRange = 15,

    VehicleSpeed = 1.0, VehicleTorque = 1.0, DriftMode = false, WallDrive = false,
    TankSpeed = 1.0, TankSmartFlak = false, FlakSize = "normal", FlakEsp = false,
    HeliAim = false, HeliAimSize = "normal",
    PlaneAim = false, PlaneAimSize = "normal",
    HovercraftFlak = false, HovercraftSpeed = 1.0,

    EspEnabled = false, EspChams = false, EspBox2D = false, EspBox3D = false,
    EspSkeleton = false, EspTracers = false, EspHealth = false, EspMine = false,
    EspFovCircle = false, EspCrosshair = false, EspHitSounds = false, HitSoundIdx = 1,
    EspVehicle = false, EspTank = false, EspHeli = false, EspPlane = false,
    EspNaval = false, EspHovercraft = false, EspSubmarine = false,
    EspBoxColor = Color3.fromRGB(255, 60, 60),

    FreeCam = false, ThirdPerson = false, NoFog = false, Fullbright = false,
    FpsBooster = false, CustomFov = 70, FovMin = 60, FovMax = 130,

    Desync = false, HudHidden = false,
}

local HIT_SOUNDS = {
    "rbxassetid://131886985", "rbxassetid://130113431", "rbxassetid://130791863",
    "rbxassetid://130707228", "rbxassetid://130770011", "rbxassetid://130797371",
    "rbxassetid://130825352", "rbxassetid://131430936", "rbxassetid://131886985",
    "rbxassetid://132284266", "rbxassetid://133241641", "rbxassetid://134082579",
    "rbxassetid://134544897", "rbxassetid://135039501", "rbxassetid://136341398",
}

local function flakSizeNum(mode)
    if mode == "small" then return 6 elseif mode == "high" then return 18 else return 10 end
end

local newcclosure = newcclosure or function(f) return f end

local function newDraw(class, props)
    local d = Drawing.new(class)
    if props then
        for k, v in pairs(props) do d[k] = v end
    end
    return d
end

local FovCircle = newDraw("Circle", {
    Radius = State.SilentFov, Color = Color3.new(1,1,1),
    Thickness = 1, NumSides = 64, Filled = false, Visible = false,
})
local CrosshairH = newDraw("Line", {Thickness = 1, Color = Color3.new(1,1,1), Visible = false})
local CrosshairV = newDraw("Line", {Thickness = 1, Color = Color3.new(1,1,1), Visible = false})

local EspCache = {}
local function createEspEntry(plr)
    if EspCache[plr] then return EspCache[plr] end
    local e = {
        box = newDraw("Square", {Thickness = 1, Filled = false}),
        name = newDraw("Text", {Size = 14, Center = true, Outline = true, OutlineColor = Color3.new(0,0,0)}),
        dist = newDraw("Text", {Size = 14, Center = true, Outline = true, OutlineColor = Color3.new(0,0,0)}),
        hpBg = newDraw("Square", {Filled = true, Color = Color3.new(0,0,0)}),
        hpFg = newDraw("Square", {Filled = true}),
        tracer = newDraw("Line", {Thickness = 1}),
        flak = newDraw("Square", {Thickness = 1, Filled = false, Color = Color3.fromRGB(255,255,0)}),
        box3d = {}, skeleton = {},
    }
    for i = 1, 12 do e.box3d[i] = newDraw("Line", {Thickness = 1, Color = State.EspBoxColor}) end
    for i = 1, 21 do e.skeleton[i] = newDraw("Line", {Thickness = 1, Color = Color3.new(1,1,1)}) end
    for _, d in pairs(e) do
        if typeof(d) == "userdata" and d.Visible ~= nil then d.Visible = false end
    end
    for _, l in ipairs(e.box3d) do l.Visible = false end
    for _, l in ipairs(e.skeleton) do l.Visible = false end
    EspCache[plr] = e
    return e
end

local function hideEsp(e)
    e.box.Visible = false; e.name.Visible = false; e.dist.Visible = false
    e.hpBg.Visible = false; e.hpFg.Visible = false; e.tracer.Visible = false
    e.flak.Visible = false
    for _, l in ipairs(e.box3d) do l.Visible = false end
    for _, l in ipairs(e.skeleton) do l.Visible = false end
end

local SKELETON_PAIRS = {
    {"Head", "Torso"}, {"Head", "UpperTorso"},
    {"Torso", "Left Arm"}, {"Torso", "Right Arm"},
    {"Torso", "Left Leg"}, {"Torso", "Right Leg"},
    {"UpperTorso", "LowerTorso"},
    {"UpperTorso", "LeftUpperArm"}, {"UpperTorso", "RightUpperArm"},
    {"LowerTorso", "LeftUpperLeg"}, {"LowerTorso", "RightUpperLeg"},
    {"LeftUpperArm", "LeftLowerArm"}, {"LeftLowerArm", "LeftHand"},
    {"RightUpperArm", "RightLowerArm"}, {"RightLowerArm", "RightHand"},
    {"LeftUpperLeg", "LeftLowerLeg"}, {"LeftLowerLeg", "LeftFoot"},
    {"RightUpperLeg", "RightLowerLeg"}, {"RightLowerLeg", "RightFoot"},
}

local function renderSkeleton(e, char)
    local idx = 0
    for _, pair in ipairs(SKELETON_PAIRS) do
        local a = char:FindFirstChild(pair[1])
        local b = char:FindFirstChild(pair[2])
        if a and b then
            local p1, o1 = Camera:WorldToViewportPoint(a.Position)
            local p2, o2 = Camera:WorldToViewportPoint(b.Position)
            idx += 1
            local line = e.skeleton[idx]
            if line then
                if o1 and o2 then
                    line.Visible = true
                    line.From = Vector2.new(p1.X, p1.Y)
                    line.To = Vector2.new(p2.X, p2.Y)
                else
                    line.Visible = false
                end
            end
        end
    end
    for i = idx + 1, #e.skeleton do e.skeleton[i].Visible = false end
end

local function render3DBox(e, hrp, head)
    local c = hrp.Position
    local topY = head.Position.Y + 0.6
    local botY = hrp.Position.Y - 3.0
    local hh = (topY - botY) / 2
    local cy = botY + hh
    local hw = 1.3
    local corners = {
        Vector3.new(c.X - hw, cy + hh, c.Z - hw),
        Vector3.new(c.X + hw, cy + hh, c.Z - hw),
        Vector3.new(c.X + hw, cy + hh, c.Z + hw),
        Vector3.new(c.X - hw, cy + hh, c.Z + hw),
        Vector3.new(c.X - hw, cy - hh, c.Z - hw),
        Vector3.new(c.X + hw, cy - hh, c.Z - hw),
        Vector3.new(c.X + hw, cy - hh, c.Z + hw),
        Vector3.new(c.X - hw, cy - hh, c.Z + hw),
    }
    local vps = {}
    for i = 1, 8 do
        local vp, on = Camera:WorldToViewportPoint(corners[i])
        if not on then
            for _, l in ipairs(e.box3d) do l.Visible = false end
            return
        end
        vps[i] = Vector2.new(vp.X, vp.Y)
    end
    local edges = {
        {1,2},{2,3},{3,4},{4,1},
        {5,6},{6,7},{7,8},{8,5},
        {1,5},{2,6},{3,7},{4,8},
    }
    for i, ed in ipairs(edges) do
        local l = e.box3d[i]
        l.Visible = true
        l.Color = State.EspBoxColor
        l.From = vps[ed[1]]
        l.To = vps[ed[2]]
    end
end

local function renderEsp()
    if not State.EspEnabled then
        for _, e in pairs(EspCache) do hideEsp(e) end
        return
    end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        local e = createEspEntry(plr)
        local char = plr.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local head = char and char:FindFirstChild("Head")
        if not (char and hum and hrp and head) or hum.Health <= 0 then
            hideEsp(e); continue
        end
        local top = head.Position + Vector3.new(0, 0.6, 0)
        local bottom = hrp.Position - Vector3.new(0, 3, 0)
        local tVP, tOn = Camera:WorldToViewportPoint(top)
        local bVP, bOn = Camera:WorldToViewportPoint(bottom)
        if not (tOn and bOn) then hideEsp(e); continue end

        local h = math.abs(bVP.Y - tVP.Y)
        local w = h * 0.55
        local x = tVP.X - w / 2
        local y = tVP.Y

        if State.EspBox2D then
            e.box.Visible = true
            e.box.Position = Vector2.new(x, y)
            e.box.Size = Vector2.new(w, h)
            e.box.Color = State.EspBoxColor
        else e.box.Visible = false end

        if State.EspBox3D then render3DBox(e, hrp, head)
        else for _, l in ipairs(e.box3d) do l.Visible = false end end

        e.name.Visible = true
        e.name.Text = plr.Name
        e.name.Position = Vector2.new(tVP.X, y - 18)
        e.name.Color = Color3.new(1,1,1)

        e.dist.Visible = true
        e.dist.Text = string.format("%d", math.floor((Camera.CFrame.Position - hrp.Position).Magnitude))
        e.dist.Position = Vector2.new(tVP.X, y + h + 2)
        e.dist.Color = Color3.new(1,1,1)

        if State.EspHealth then
            local ratio = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
            e.hpBg.Visible = true
            e.hpBg.Position = Vector2.new(x - 5, y)
            e.hpBg.Size = Vector2.new(3, h)
            e.hpFg.Visible = true
            e.hpFg.Position = Vector2.new(x - 5, y + h * (1 - ratio))
            e.hpFg.Size = Vector2.new(3, h * ratio)
            e.hpFg.Color = Color3.fromRGB(0,255,0):Lerp(Color3.fromRGB(255,0,0), 1 - ratio)
        else
            e.hpBg.Visible = false; e.hpFg.Visible = false
        end

        if State.EspTracers then
            e.tracer.Visible = true
            e.tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
            e.tracer.To = Vector2.new(tVP.X, y + h / 2)
            e.tracer.Color = Color3.new(1,1,1)
        else e.tracer.Visible = false end

        if State.EspSkeleton then renderSkeleton(e, char)
        else for _, l in ipairs(e.skeleton) do l.Visible = false end end

        if State.FlakEsp and head:GetAttribute("OrigSize") then
            local fVP, fOn = Camera:WorldToViewportPoint(head.Position)
            if fOn then
                local sz = math.clamp(1000 / math.max((Camera.CFrame.Position - head.Position).Magnitude, 1), 12, 80)
                e.flak.Visible = true
                e.flak.Position = Vector2.new(fVP.X - sz/2, fVP.Y - sz/2)
                e.flak.Size = Vector2.new(sz, sz)
            else e.flak.Visible = false end
        else e.flak.Visible = false end

        if State.EspChams then
            if not e.highlight or not e.highlight.Parent then
                local hl = Instance.new("Highlight")
                hl.Parent = char
                hl.FillColor = State.EspBoxColor
                hl.OutlineColor = Color3.new(1,1,1)
                hl.FillTransparency = 0.5
                e.highlight = hl
            end
        elseif e.highlight then
            e.highlight:Destroy()
            e.highlight = nil
        end
    end
end

local VehicleCache = {}
local VEHICLE_KEYWORDS = {
    vehicle = {"vehicle","truck","car","buggy"},
    tank = {"tank"},
    heli = {"heli","chopper"},
    plane = {"plane","jet","aircraft"},
    naval = {"boat","ship","naval"},
    hovercraft = {"hovercraft"},
    submarine = {"submarine","sub"},
}

local function renderVehicleEsp()
    local active = State.EspVehicle or State.EspTank or State.EspHeli
        or State.EspPlane or State.EspNaval or State.EspHovercraft or State.EspSubmarine
    if not active then
        for _, e in pairs(VehicleCache) do hideEsp(e) end
        return
    end
    local seen = {}
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if not obj:IsA("Model") or not obj.PrimaryPart then continue end
        local lname = obj.Name:lower()
        local category = nil
        for cat, words in pairs(VEHICLE_KEYWORDS) do
            for _, word in ipairs(words) do
                if lname:find(word) then category = cat; break end
            end
            if category then break end
        end
        if not category then continue end
        local allowed = (
            (category == "vehicle" and State.EspVehicle) or
            (category == "tank" and State.EspTank) or
            (category == "heli" and State.EspHeli) or
            (category == "plane" and State.EspPlane) or
            (category == "naval" and State.EspNaval) or
            (category == "hovercraft" and State.EspHovercraft) or
            (category == "submarine" and State.EspSubmarine)
        )
        if not allowed then continue end
        seen[obj] = true
        if not VehicleCache[obj] then
            VehicleCache[obj] = {
                box = newDraw("Square", {Thickness = 1, Color = Color3.fromRGB(255,165,0)}),
                name = newDraw("Text", {Size = 14, Center = true, Outline = true, Color = Color3.fromRGB(255,200,100)}),
                dist = newDraw("Text", {Size = 12, Center = true, Outline = true, Color = Color3.fromRGB(255,200,100)}),
            }
        end
        local e = VehicleCache[obj]
        local pos = obj.PrimaryPart.Position
        local dist = (Camera.CFrame.Position - pos).Magnitude
        if dist > 4000 then hideEsp(e); continue end
        local vp, on = Camera:WorldToViewportPoint(pos)
        if not on then hideEsp(e); continue end
        local size = math.clamp(2000 / dist, 20, 140)
        e.box.Visible = true
        e.box.Position = Vector2.new(vp.X - size/2, vp.Y - size/2)
        e.box.Size = Vector2.new(size, size)
        e.name.Visible = true
        e.name.Text = obj.Name
        e.name.Position = Vector2.new(vp.X, vp.Y - size/2 - 16)
        e.dist.Visible = true
        e.dist.Text = string.format("%d", math.floor(dist))
        e.dist.Position = Vector2.new(vp.X, vp.Y + size/2 + 2)
    end
    for obj, e in pairs(VehicleCache) do
        if not seen[obj] then hideEsp(e) end
    end
end

local BulletRemote = nil
pcall(function()
    BulletRemote = game:GetService("ReplicatedStorage")
        :WaitForChild("BulletFireSystem", 10)
        :WaitForChild("FireBullet", 5)
end)

local function visibleFromCamera(targetPart)
    local origin = Camera.CFrame.Position
    local dir = (targetPart.Position - origin)
    local ray = Ray.new(origin, dir)
    local hit = Workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character, targetPart.Parent})
    return hit == nil
end

local function getClosestTarget(fov, needVisible)
    local closest, bestDist = nil, math.huge
    local mouse = UserInput:GetMouseLocation()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        local char = plr.Character
        if not char then continue end
        local part = char:FindFirstChild(State.AimbotPart)
        local hum = char:FindFirstChildOfClass("Humanoid")
        if not (part and hum) or hum.Health <= 0 then continue end
        local sp, on = Camera:WorldToViewportPoint(part.Position)
        if not on then continue end
        local dist = (mouse - Vector2.new(sp.X, sp.Y)).Magnitude
        if dist > fov then continue end
        if needVisible and not visibleFromCamera(part) then continue end
        if dist < bestDist then bestDist = dist; closest = plr end
    end
    return closest
end

local oldNamecall
if BulletRemote then
    oldNamecall = hookmetamethod(BulletRemote, "__namecall", newcclosure(function(self, ...)
        if typeof(self) == "Instance" and getnamecallmethod() == "FireServer" and self == BulletRemote then
            local args = {...}
            if State.SilentAim or State.AimbotRage or State.AimbotLegit then
                local target = getClosestTarget(State.SilentFov, State.VisibleCheck)
                if target and target.Character then
                    local part = target.Character:FindFirstChild(State.AimbotPart)
                    if part then
                        args[2] = part
                        args[3] = part.Position
                    end
                end
            end
            oldNamecall(self, unpack(args))
            if State.RapidFire then
                for i = 1, 3 do
                    task.spawn(function() oldNamecall(self, unpack(args)) end)
                end
            end
            return
        end
        return oldNamecall(self, ...)
    end))
end

local function aimbotLegit(dt)
    local target = getClosestTarget(State.SilentFov, State.VisibleCheck)
    if not target or not target.Character then return end
    local part = target.Character:FindFirstChild(State.AimbotPart)
    if not part then return end
    local sp, on = Camera:WorldToViewportPoint(part.Position)
    if not on then return end
    local cur = UserInput:GetMouseLocation()
    local smooth = math.clamp(State.LegitSmooth * dt * 50, 0, 1)
    pcall(mousemoverel, (sp.X - cur.X) * smooth, (sp.Y - cur.Y) * smooth)
end

local function aimbotRage()
    local target = getClosestTarget(State.SilentFov, State.VisibleCheck)
    if not target or not target.Character then return end
    local part = target.Character:FindFirstChild(State.AimbotPart)
    if not part then return end
    local sp, on = Camera:WorldToViewportPoint(part.Position)
    if not on then return end
    local cur = UserInput:GetMouseLocation()
    pcall(mousemoverel, sp.X - cur.X, sp.Y - cur.Y)
end

local function triggerbot()
    local mouse = UserInput:GetMouseLocation()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        local char = plr.Character
        local head = char and char:FindFirstChild("Head")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not (head and hum) or hum.Health <= 0 then continue end
        local sp, on = Camera:WorldToViewportPoint(head.Position)
        if not on then continue end
        if (mouse - Vector2.new(sp.X, sp.Y)).Magnitude < State.TriggerRange then
            pcall(mouse1click)
            return
        end
    end
end

local function setHitbox(part, size)
    if not part or not part:IsA("BasePart") then return end
    if not part:GetAttribute("OrigSize") then
        part:SetAttribute("OrigSize", part.Size)
    end
    if size then
        part.Size = Vector3.new(size, size, size)
        part.Transparency = 0.7
        part.CanCollide = false
    else
        local orig = part:GetAttribute("OrigSize")
        if orig then part.Size = orig end
        part.Transparency = 0
        part.CanCollide = true
    end
end

local function applyHitboxExpander(size)
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr == LocalPlayer then continue end
        local char = plr.Character
        if not char then continue end
        setHitbox(char:FindFirstChild("Head"), size)
        setHitbox(char:FindFirstChild("HumanoidRootPart"), size)
    end
end

local FarmPrompts = {cash = {}, oil = {}, parts = {}, build = {}, capture = {}}
local lastFarmScan = 0
local function scanFarm()
    local now = tick()
    if now - lastFarmScan < 1.5 then return end
    lastFarmScan = now
    for k in pairs(FarmPrompts) do FarmPrompts[k] = {} end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if not obj:IsA("ProximityPrompt") then continue end
        local anc = ""
        local p = obj.Parent
        local depth = 0
        while p and p ~= Workspace and depth < 5 do
            anc = anc .. " " .. p.Name:lower()
            p = p.Parent
            depth += 1
        end
        if anc:find("cash") or anc:find("money") or anc:find("atm") then
            table.insert(FarmPrompts.cash, obj)
        elseif anc:find("oil") or anc:find("fuel") or anc:find("barrel") then
            table.insert(FarmPrompts.oil, obj)
        elseif anc:find("part") or anc:find("supply") or anc:find("crate") then
            table.insert(FarmPrompts.parts, obj)
        elseif anc:find("build") or anc:find("construct") or anc:find("upgrade") then
            table.insert(FarmPrompts.build, obj)
        elseif anc:find("capture") or anc:find("flag") or anc:find("point") then
            table.insert(FarmPrompts.capture, obj)
        end
    end
end

local function runFarm()
    local hrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local function handle(prompts, enabled)
        if not enabled then return end
        for _, prompt in ipairs(prompts) do
            if not prompt.Enabled then continue end
            local parent = prompt.Parent
            if parent and parent:IsA("BasePart") then
                local dist = (parent.Position - hrp.Position).Magnitude
                if State.FarmTeleport and dist > State.FarmRange then
                    hrp.CFrame = CFrame.new(parent.Position + Vector3.new(0, 4, 0))
                end
            end
            pcall(fireproximityprompt, prompt)
        end
    end
    handle(FarmPrompts.cash, State.AutoCash)
    handle(FarmPrompts.oil, State.AutoOil)
    handle(FarmPrompts.parts, State.AutoParts)
    handle(FarmPrompts.build, State.AutoBuild)
    handle(FarmPrompts.capture, State.AutoCapture)
end

local function getSeatedVehicle()
    local char = LocalPlayer.Character
    if not char then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or not hum.SeatPart then return nil end
    local seat = hum.SeatPart
    local model = seat and seat.Parent
    if model and model:IsA("Model") and model.PrimaryPart then return model end
    local p = seat
    for _ = 1, 3 do
        p = p.Parent
        if p and p:IsA("Model") then return p end
    end
    return nil
end

local function applyVehicleMods()
    local model = getSeatedVehicle()
    if not model then return end
    local isTank = model.Name:lower():find("tank")
    local isHover = model.Name:lower():find("hover")
    local speedMult = State.VehicleSpeed
    if isTank then speedMult = State.TankSpeed
    elseif isHover then speedMult = State.HovercraftSpeed end
    local torqueMult = State.VehicleTorque

    for _, obj in ipairs(model:GetDescendants()) do
        if obj:IsA("BodyVelocity") then
            if not obj:GetAttribute("OrigVelocity") then
                obj:SetAttribute("OrigVelocity", obj.Velocity)
                obj:SetAttribute("OrigMaxForce", obj.MaxForce)
            end
            obj.Velocity = obj:GetAttribute("OrigVelocity") * speedMult
            obj.MaxForce = obj:GetAttribute("OrigMaxForce") * torqueMult
        elseif obj:IsA("VectorForce") then
            if not obj:GetAttribute("OrigForce") then
                obj:SetAttribute("OrigForce", obj.Force)
            end
            obj.Force = obj:GetAttribute("OrigForce") * torqueMult
        end
    end

    if State.WallDrive then
        local pp = model.PrimaryPart
        if pp then
            local bv = pp:FindFirstChild("__WallDrive") or Instance.new("BodyVelocity")
            bv.Name = "__WallDrive"
            bv.Parent = pp
            bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bv.Velocity = Vector3.new(0, 30, 0)
        end
    end

    if State.DriftMode then
        local pp = model.PrimaryPart
        if pp then
            local bv = pp:FindFirstChild("__Drift")
            if not bv then
                bv = Instance.new("BodyAngularVelocity")
                bv.Name = "__Drift"
                bv.Parent = pp
                bv.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
                bv.AngularVelocity = Vector3.new(0, 4, 0)
            end
        end
    elseif model.PrimaryPart then
        local bv = model.PrimaryPart:FindFirstChild("__Drift")
        if bv then bv:Destroy() end
    end
end

local hitSound = Instance.new("Sound")
hitSound.SoundId = HIT_SOUNDS[State.HitSoundIdx]
hitSound.Parent = SoundService
hitSound.Volume = 1

local function hookCharacter(char)
    local hum = char:WaitForChild("Humanoid", 5)
    if not hum then return end
    local last = hum.Health
    hum.HealthChanged:Connect(function(h)
        if State.EspHitSounds and h < last then
            hitSound.SoundId = HIT_SOUNDS[State.HitSoundIdx] or HIT_SOUNDS[1]
            hitSound:Play()
        end
        last = h
    end)
end

for _, plr in ipairs(Players:GetPlayers()) do
    if plr == LocalPlayer then continue end
    if plr.Character then hookCharacter(plr.Character) end
    plr.CharacterAdded:Connect(hookCharacter)
end
Players.PlayerAdded:Connect(function(plr)
    plr.CharacterAdded:Connect(hookCharacter)
end)

local origCameraSubject = nil
local function updateFreeCam(dt)
    if State.FreeCam then
        if not origCameraSubject then
            origCameraSubject = Camera.CameraSubject
            Camera.CameraSubject = nil
        end
        local move = Vector3.new()
        if UserInput:IsKeyDown(Enum.KeyCode.W) then move += Camera.CFrame.LookVector end
        if UserInput:IsKeyDown(Enum.KeyCode.S) then move -= Camera.CFrame.LookVector end
        if UserInput:IsKeyDown(Enum.KeyCode.A) then move -= Camera.CFrame.RightVector end
        if UserInput:IsKeyDown(Enum.KeyCode.D) then move += Camera.CFrame.RightVector end
        if UserInput:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.new(0,1,0) end
        if UserInput:IsKeyDown(Enum.KeyCode.LeftShift) then move -= Vector3.new(0,1,0) end
        Camera.CFrame = Camera.CFrame + move * 80 * dt
    elseif origCameraSubject then
        Camera.CameraSubject = origCameraSubject
        origCameraSubject = nil
    end
end

local function applyFpsBooster()
    Lighting.GlobalShadows = not State.FpsBooster
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke")
           or obj:IsA("Fire") or obj:IsA("Shadow") then
            obj.Enabled = not State.FpsBooster
        end
    end
end

local function serverHop()
    local ok, resp = pcall(function()
        return request({
            Url = string.format("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100", PlaceId),
            Method = "GET",
        })
    end)
    if not ok or not resp or not resp.Body then return end
    local data = HttpService:JSONDecode(resp.Body)
    if not data.data or #data.data == 0 then return end
    local best = data.data[1]
    for _, srv in ipairs(data.data) do
        if srv.playing < best.playing then best = srv end
    end
    game:GetService("TeleportService"):TeleportToPlaceInstance(PlaceId, best.id, LocalPlayer)
end

RunService.Heartbeat:Connect(function(dt)
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local hrp = char and char:FindFirstChild("HumanoidRootPart")

    if hum then
        hum.WalkSpeed = State.Speed
        hum.JumpPower = State.Jump
    end
    if State.Fly and hrp then
        local move = Vector3.new()
        if UserInput:IsKeyDown(Enum.KeyCode.W) then move += Camera.CFrame.LookVector end
        if UserInput:IsKeyDown(Enum.KeyCode.S) then move -= Camera.CFrame.LookVector end
        if UserInput:IsKeyDown(Enum.KeyCode.A) then move -= Camera.CFrame.RightVector end
        if UserInput:IsKeyDown(Enum.KeyCode.D) then move += Camera.CFrame.RightVector end
        if UserInput:IsKeyDown(Enum.KeyCode.Space) then move += Vector3.new(0,1,0) end
        hrp.Velocity = move.Unit * State.FlySpeed
    end
    if State.Noclip and char then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then part.CanCollide = false end
        end
    end
    if State.NoFall and hrp and hrp.Velocity.Y < -50 then
        hrp.Velocity = Vector3.new(hrp.Velocity.X, 0, hrp.Velocity.Z)
    end
    if State.BunnyHop and hum and hum.FloorMaterial ~= Enum.Material.Air then
        hum.Jump = true
    end
    if State.Spinbot and hrp then
        hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(45), 0)
    end
    if State.InfOxygen and char then
        local oxyAttr = LocalPlayer:GetAttribute("Oxygen")
        if typeof(oxyAttr) == "number" then LocalPlayer:SetAttribute("Oxygen", 100) end
        local oxyVal = char:FindFirstChild("Oxygen")
        if oxyVal and oxyVal:IsA("ValueBase") then oxyVal.Value = 100 end
    end
    if State.FastRevive then
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("ProximityPrompt") and obj.Parent and obj.Parent.Name:lower():find("revive") then
                pcall(fireproximityprompt, obj)
            end
        end
    end

    if State.AimbotLegit then aimbotLegit(dt) end
    if State.AimbotRage then aimbotRage() end
    if State.TriggerBot then triggerbot() end

    if State.HitboxExpander then
        applyHitboxExpander(State.HitboxSize)
    elseif State.TankSmartFlak or State.HovercraftFlak then
        local model = getSeatedVehicle()
        if model then
            local size = flakSizeNum(State.FlakSize)
            if State.HeliAim then size = flakSizeNum(State.HeliAimSize) end
            if State.PlaneAim then size = flakSizeNum(State.PlaneAimSize) end
            applyHitboxExpander(size)
        else
            applyHitboxExpander(nil)
        end
    else
        applyHitboxExpander(nil)
    end

    applyVehicleMods()
    scanFarm()
    runFarm()
    updateFreeCam(dt)

    LocalPlayer.CameraMaxZoomDistance = State.ThirdPerson and 30 or 0
    if State.Fullbright then
        Lighting.Ambient = Color3.new(1,1,1)
        Lighting.OutdoorAmbient = Color3.new(1,1,1)
    end
    if State.NoFog then Lighting.FogEnd = 100000 end
    Camera.FieldOfView = State.CustomFov

    FovCircle.Visible = State.EspFovCircle
    FovCircle.Radius = State.SilentFov
    if State.EspCrosshair then
        local mid = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        CrosshairH.Visible = true
        CrosshairH.From = mid + Vector2.new(-8, 0)
        CrosshairH.To = mid + Vector2.new(8, 0)
        CrosshairV.Visible = true
        CrosshairV.From = mid + Vector2.new(0, -8)
        CrosshairV.To = mid + Vector2.new(0, 8)
    else
        CrosshairH.Visible = false
        CrosshairV.Visible = false
    end

    renderEsp()
    renderVehicleEsp()
end)

task.spawn(function()
    while task.wait(3) do applyFpsBooster() end
end)

local win = imgui.create("War Tycoon Hub | Real")
local tabs = win:CreateTabs()

local function buildTab(tabName, items)
    local tab = tabs:CreateTab(tabName)
    for _, it in ipairs(items) do
        local kind = it[1]
        local label = it[2]
        local key = it[3]
        if kind == "check" then
            tab:Checkbox(label, State[key], function(v) State[key] = v end)
        elseif kind == "slider" then
            tab:Slider(label, State[key], it[4], it[5], function(v) State[key] = v end)
        elseif kind == "combo" then
            tab:Combo(label, it[4], it[5], function(v) State[key] = v end)
        elseif kind == "btn" then
            tab:Button(label, it[4])
        elseif kind == "text" then
            tab:Text(label)
        elseif kind == "sep" then
            tab:Separator()
        end
    end
end

buildTab("Main", {
    {"slider", "Speed", "Speed", 16, 200},
    {"slider", "Jump", "Jump", 50, 300},
    {"check", "Fly", "Fly"},
    {"slider", "Fly Speed", "FlySpeed", 10, 300},
    {"check", "No Fall Damage", "NoFall"},
    {"check", "BunnyHop", "BunnyHop"},
    {"check", "Noclip", "Noclip"},
    {"check", "Infinity Oxygen", "InfOxygen"},
    {"check", "Fast Revive", "FastRevive"},
    {"check", "Spinbot", "Spinbot"},
    {"sep"},
    {"combo", "TP Mode", "TpMode", {"Instant", "Tween"}, 1},
    {"slider", "TP Delay", "TpDelay", 0.05, 1},
    {"btn", "TP to Spawn", nil, function()
        local char = LocalPlayer.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
        end
    end},
})

buildTab("Rage", {
    {"check", "Rapid Fire", "RapidFire"},
    {"check", "No Recoil", "NoRecoil"},
    {"check", "No Spread", "NoSpread"},
    {"check", "Infinite Ammo", "InfAmmo"},
    {"check", "Instant Reload", "InstantReload"},
    {"check", "TriggerBot", "TriggerBot"},
    {"slider", "Trigger Range", "TriggerRange", 5, 80},
    {"sep"},
    {"check", "Hitbox Expander", "HitboxExpander"},
    {"slider", "Hitbox Size", "HitboxSize", 5, 30},
    {"sep"},
    {"check", "Silent Aim", "SilentAim"},
    {"slider", "Silent FOV", "SilentFov", 50, 600},
    {"check", "Aimbot Legit", "AimbotLegit"},
    {"slider", "Legit Smooth", "LegitSmooth", 0.05, 1},
    {"check", "Aimbot Rage", "AimbotRage"},
    {"check", "Visible Check", "VisibleCheck"},
    {"combo", "Target Part", "AimbotPart", {"Head", "HumanoidRootPart", "UpperTorso"}, 1},
})

buildTab("Farm", {
    {"check", "Auto Collect Cash", "AutoCash"},
    {"check", "Auto Oil / Resource", "AutoOil"},
    {"check", "Auto Take Parts", "AutoParts"},
    {"check", "Auto Build / Upgrade", "AutoBuild"},
    {"check", "Auto Capture", "AutoCapture"},
    {"check", "Teleport to Prompt", "FarmTeleport"},
    {"slider", "Farm Range", "FarmRange", 5, 100},
})

buildTab("Vehicles", {
    {"text", "Ground Vehicle"},
    {"slider", "Speed", "VehicleSpeed", 0.5, 3},
    {"slider", "Torque", "VehicleTorque", 0.5, 3},
    {"check", "Drift Mode", "DriftMode"},
    {"check", "Wall-Drive / Climb", "WallDrive"},
    {"sep"},
    {"text", "Tanks"},
    {"slider", "Tank Speed", "TankSpeed", 0.5, 3},
    {"check", "Tank Smart Flak", "TankSmartFlak"},
    {"combo", "Flak Size", "FlakSize", {"small", "normal", "high"}, 2},
    {"check", "Flak ESP", "FlakEsp"},
    {"sep"},
    {"text", "Helicopters"},
    {"check", "Heli Silent Aim", "HeliAim"},
    {"combo", "Heli Aim Size", "HeliAimSize", {"small", "normal", "high"}, 2},
    {"sep"},
    {"text", "Planes"},
    {"check", "Plane Silent Aim", "PlaneAim"},
    {"combo", "Plane Aim Size", "PlaneAimSize", {"small", "normal", "high"}, 2},
    {"sep"},
    {"text", "Naval (no functions)"},
    {"text", "Hovercrafts"},
    {"check", "Hovercraft Smart Flak", "HovercraftFlak"},
    {"slider", "Hovercraft Speed", "HovercraftSpeed", 0.5, 3},
})

buildTab("ESP", {
    {"check", "ESP Enabled", "EspEnabled"},
    {"check", "Chams", "EspChams"},
    {"check", "2D Box", "EspBox2D"},
    {"check", "3D Box", "EspBox3D"},
    {"check", "Skeleton", "EspSkeleton"},
    {"check", "Tracers", "EspTracers"},
    {"check", "Health Bars", "EspHealth"},
    {"check", "Hit Sounds", "EspHitSounds"},
    {"sep"},
    {"check", "FOV Circle", "EspFovCircle"},
    {"check", "Custom Crosshair", "EspCrosshair"},
    {"slider", "Camera FOV", "CustomFov", 60, 130},
    {"sep"},
    {"check", "Vehicle ESP", "EspVehicle"},
    {"check", "Tank ESP", "EspTank"},
    {"check", "Heli ESP", "EspHeli"},
    {"check", "Plane ESP", "EspPlane"},
    {"check", "Naval ESP", "EspNaval"},
    {"check", "Hovercraft ESP", "EspHovercraft"},
    {"check", "Submarine ESP", "EspSubmarine"},
})

buildTab("Visuals", {
    {"check", "FreeCam (Shift + P)", "FreeCam"},
    {"check", "Third-Person", "ThirdPerson"},
    {"check", "No Fog", "NoFog"},
    {"check", "Fullbright", "Fullbright"},
    {"check", "FPS Booster", "FpsBooster"},
})

buildTab("Misc", {
    {"check", "Desync / Fake Lag", "Desync"},
    {"btn", "Server Hop (Low Pop)", nil, serverHop},
    {"text", "Panic key: Delete"},
    {"text", "Hide HUD: Home"},
})

buildTab("Settings", {
    {"btn", "Save Config", nil, function()
        local data = {}
        for k, v in pairs(State) do
            if type(v) == "number" or type(v) == "boolean" or type(v) == "string" then
                data[k] = v
            end
        end
        writefile("war_tycoon_config.json", HttpService:JSONEncode(data))
    end},
    {"btn", "Load Config", nil, function()
        if isfile("war_tycoon_config.json") then
            local ok, data = pcall(function()
                return HttpService:JSONDecode(readfile("war_tycoon_config.json"))
            end)
            if ok and data then
                for k, v in pairs(data) do
                    if State[k] ~= nil then State[k] = v end
                end
            end
        end
    end},
    {"check", "Hide HUD (Home)", "HudHidden"},
})

UserInput.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.Home then
        State.HudHidden = not State.HudHidden
        win:SetVisible(not State.HudHidden)
    elseif input.KeyCode == Enum.KeyCode.Delete then
        for _, e in pairs(EspCache) do hideEsp(e) end
        for _, e in pairs(VehicleCache) do hideEsp(e) end
        for _, e in pairs(EspCache) do
            if e.highlight then e.highlight:Destroy() end
        end
        FovCircle.Visible = false
        CrosshairH.Visible = false
        CrosshairV.Visible = false
        if oldNamecall and BulletRemote then
            pcall(function() hookmetamethod(BulletRemote, "__namecall", oldNamecall) end)
        end
        win:SetVisible(false)
    elseif input.KeyCode == Enum.KeyCode.P and UserInput:IsKeyDown(Enum.KeyCode.LeftShift) then
        State.FreeCam = not State.FreeCam
    end
end)

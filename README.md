--!nonstrict
--[[
    Omega UI Library
    ----------------
    A production-quality Roblox UI library.

    Hierarchy: Omega -> Window -> Tab -> (Subtab) -> Section -> Component

    Quick start:
        local Omega  = require(path.To.OmegaUI)
        local Window = Omega:CreateWindow({ Title = "OMEGA" })
        local Home   = Window:CreateHomeTab()
        local Main   = Window:CreateTab({ Name = "Main", Icon = "gamepad" })
        local Sec    = Main:CreateSection({ Name = "General" })
        Sec:CreateToggle({ Name = "Enable", Default = false, Callback = print })
        Window:CreateSettingsTab()

    See OmegaUI_Docs.md for the full reference and OmegaUI_Example.luau
    for a comprehensive demonstration.
]]

local Omega = {}
Omega.__index = Omega
Omega.Version = "1.1.0"
Omega.Name    = "Omega"

-- ============================================================================
-- SECTION 1: SERVICES (cached once)
-- ============================================================================

local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local Players          = game:GetService("Players")
local HttpService      = game:GetService("HttpService")
local GuiService       = game:GetService("GuiService")
local Stats            = game:GetService("Stats")
local MarketplaceService = game:GetService("MarketplaceService")
local CoreGui          = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer

-- ============================================================================
-- SECTION 2: UTILITIES
-- ============================================================================

local Util = {}

function Util.clamp(n: number, min: number, max: number): number
    if n < min then return min end
    if n > max then return max end
    return n
end

function Util.round(n: number, step: number?): number
    local s = step or 1
    return math.floor(n / s + 0.5) * s
end

function Util.lerp(a: number, b: number, t: number): number
    return a + (b - a) * t
end

function Util.map(n: number, inMin: number, inMax: number, outMin: number, outMax: number): number
    if inMax == inMin then return outMin end
    return outMin + (n - inMin) * (outMax - outMin) / (inMax - inMin)
end

function Util.deepCopy<T>(tbl: T): T
    if type(tbl) ~= "table" then return tbl end
    local result = {}
    for k, v in pairs(tbl :: any) do
        if type(v) == "table" then
            result[k] = Util.deepCopy(v)
        else
            result[k] = v
        end
    end
    return (result :: any) :: T
end

function Util.merge(base: {[string]: any}, override: {[string]: any}?): {[string]: any}
    local result = Util.deepCopy(base)
    if override then
        for k, v in pairs(override) do
            result[k] = v
        end
    end
    return result
end

-- Build an Instance with properties and children in one call.
function Util.new(className: string, props: {[string]: any}?, children: {Instance}?): Instance
    local inst = Instance.new(className)
    if props then
        for k, v in pairs(props) do
            if k ~= "Parent" then
                (inst :: any)[k] = v
            end
        end
        if props.Parent then
            inst.Parent = props.Parent
        end
    end
    if children then
        for _, c in ipairs(children) do
            c.Parent = inst
        end
    end
    return inst
end

-- Convert any Color3 to a HEX string "#RRGGBB".
function Util.toHex(color: Color3): string
    return string.format("#%02X%02X%02X",
        math.floor(color.R * 255 + 0.5),
        math.floor(color.G * 255 + 0.5),
        math.floor(color.B * 255 + 0.5))
end

-- Parse "#RRGGBB" / "RRGGBB" / "#RGB" / "RGB" -> Color3, or nil if invalid.
function Util.fromHex(hex: string): Color3?
    if type(hex) ~= "string" then return nil end
    local s = hex:gsub("#", ""):gsub("%s", "")
    if #s == 3 then
        s = s:sub(1,1):rep(2) .. s:sub(2,2):rep(2) .. s:sub(3,3):rep(2)
    end
    if #s ~= 6 or s:match("[^%x]") then return nil end
    local r = tonumber(s:sub(1,2), 16)
    local g = tonumber(s:sub(3,4), 16)
    local b = tonumber(s:sub(5,6), 16)
    if not (r and g and b) then return nil end
    return Color3.fromRGB(r, g, b)
end

function Util.lerpColor(a: Color3, b: Color3, t: number): Color3
    return a:Lerp(b, t)
end

-- Safe pcall wrapper that logs errors through warn but never throws.
function Util.safeCall(fn: (...any) -> ...any, ...): (boolean, ...any)
    if type(fn) ~= "function" then return false end
    local args = {...}
    local results = table.pack(pcall(function() return fn(table.unpack(args)) end))
    if not results[1] then
        warn("[Omega] Callback error: " .. tostring(results[2]))
    end
    return table.unpack(results)
end

function Util.truncate(text: string, max: number): string
    if #text <= max then return text end
    return text:sub(1, max - 1) .. "…"
end

-- Format seconds as H:MM:SS / M:SS.
function Util.formatDuration(seconds: number): string
    seconds = math.floor(seconds)
    local h = math.floor(seconds / 3600)
    local m = math.floor((seconds % 3600) / 60)
    local s = seconds % 60
    if h > 0 then
        return string.format("%d:%02d:%02d", h, m, s)
    end
    return string.format("%d:%02d", m, s)
end

function Util.now(): number
    return os.time()
end

-- Return a stable unique id for an object (used for flags when none given).
local _uidCounter = 0
function Util.uid(prefix: string?): string
    _uidCounter += 1
    return (prefix or "id") .. "_" .. tostring(_uidCounter)
end

-- Pointer position in the same space as AbsolutePosition for Omega's
-- ScreenGui (which respects the top bar inset).
function Util.pointer(): Vector2
    return UserInputService:GetMouseLocation() - GuiService:GetGuiInset()
end

Omega._Util = Util

-- ============================================================================
-- SECTION 3: JANITOR / CLEANUP
-- ============================================================================

local Janitor = {}
Janitor.__index = Janitor

function Janitor.new()
    return setmetatable({ _tasks = {}, _destroyed = false }, Janitor)
end

function Janitor:Add(job: any, methodName: string?)
    if self._destroyed then
        -- Clean up immediately if the janitor has already been destroyed.
        if methodName then
            pcall(function() job[methodName](job) end)
        elseif typeof(job) == "RBXScriptConnection" then
            job:Disconnect()
        elseif typeof(job) == "Instance" then
            job:Destroy()
        elseif type(job) == "function" then
            pcall(job)
        elseif type(job) == "thread" then
            pcall(task.cancel, job)
        end
        return job
    end
    table.insert(self._tasks, { task = job, method = methodName })
    return job
end

function Janitor:Remove(job: any)
    for i = #self._tasks, 1, -1 do
        if self._tasks[i].task == job then
            table.remove(self._tasks, i)
        end
    end
end

function Janitor:Clean()
    local tasks = self._tasks
    self._tasks = {}
    -- Clean in reverse creation order so later resources release first.
    for i = #tasks, 1, -1 do
        local entry = tasks[i]
        local job, method = entry.task, entry.method
        local ok, err = pcall(function()
            if method then
                job[method](job)
            elseif typeof(job) == "RBXScriptConnection" then
                job:Disconnect()
            elseif typeof(job) == "Instance" then
                job:Destroy()
            elseif type(job) == "function" then
                job()
            elseif type(job) == "thread" then
                task.cancel(job)
            elseif type(job) == "table" and job.Destroy then
                job:Destroy()
            end
        end)
        if not ok then
            warn("[Omega] Janitor cleanup failed: " .. tostring(err))
        end
    end
end

function Janitor:Destroy()
    self:Clean()
    self._destroyed = true
end

Omega._Janitor = Janitor

-- ============================================================================
-- SECTION 4: ICON REGISTRY
-- ============================================================================
-- The complete LucideBlox icon set, generated from
-- https://github.com/frappedevs/lucideblox/blob/master/src/modules/util/icons.json
-- Bundled so Omega never needs an HTTP request for icons.

local Icons = {
    ["CD"] = "rbxassetid://7734110220",
    ["activity"] = "rbxassetid://7733655755",
    ["airplay"] = "rbxassetid://7733655834",
    ["alarm-check"] = "rbxassetid://7733655912",
    ["alarm-clock"] = "rbxassetid://7733656100",
    ["alarm-clock-off"] = "rbxassetid://7733656003",
    ["alarm-minus"] = "rbxassetid://7733656164",
    ["alarm-plus"] = "rbxassetid://7733658066",
    ["album"] = "rbxassetid://7733658133",
    ["alert-circle"] = "rbxassetid://7733658271",
    ["alert-octagon"] = "rbxassetid://7733658335",
    ["alert-triangle"] = "rbxassetid://7733658504",
    ["align-center"] = "rbxassetid://7733909776",
    ["align-center-horizontal"] = "rbxassetid://8997380477",
    ["align-center-vertical"] = "rbxassetid://8997380737",
    ["align-end-horizontal"] = "rbxassetid://8997380820",
    ["align-end-vertical"] = "rbxassetid://8997380907",
    ["align-horizonal-distribute-center"] = "rbxassetid://8997381028",
    ["align-horizonal-distribute-end"] = "rbxassetid://8997381144",
    ["align-horizonal-distribute-start"] = "rbxassetid://8997381290",
    ["align-horizontal-justify-center"] = "rbxassetid://8997381461",
    ["align-horizontal-justify-end"] = "rbxassetid://8997381549",
    ["align-horizontal-justify-start"] = "rbxassetid://8997381652",
    ["align-horizontal-space-around"] = "rbxassetid://8997381738",
    ["align-horizontal-space-between"] = "rbxassetid://8997381854",
    ["align-justify"] = "rbxassetid://7733661326",
    ["align-left"] = "rbxassetid://7733911357",
    ["align-right"] = "rbxassetid://7733663582",
    ["align-start-horizontal"] = "rbxassetid://8997381965",
    ["align-start-vertical"] = "rbxassetid://8997382085",
    ["align-vertical-distribute-center"] = "rbxassetid://8997382212",
    ["align-vertical-distribute-end"] = "rbxassetid://8997382326",
    ["align-vertical-distribute-start"] = "rbxassetid://8997382428",
    ["align-vertical-justify-center"] = "rbxassetid://8997382502",
    ["align-vertical-justify-end"] = "rbxassetid://8997382584",
    ["align-vertical-justify-start"] = "rbxassetid://8997382639",
    ["align-vertical-space-around"] = "rbxassetid://8997382708",
    ["align-vertical-space-between"] = "rbxassetid://8997382793",
    ["anchor"] = "rbxassetid://7733911490",
    ["aperture"] = "rbxassetid://7733666258",
    ["archive"] = "rbxassetid://7733911621",
    ["arrow-big-down"] = "rbxassetid://7733668653",
    ["arrow-big-left"] = "rbxassetid://7733911731",
    ["arrow-big-right"] = "rbxassetid://7733671493",
    ["arrow-big-up"] = "rbxassetid://7733671663",
    ["arrow-down"] = "rbxassetid://7733672933",
    ["arrow-down-circle"] = "rbxassetid://7733671763",
    ["arrow-down-left"] = "rbxassetid://7733672282",
    ["arrow-down-right"] = "rbxassetid://7733672831",
    ["arrow-left"] = "rbxassetid://7733673136",
    ["arrow-left-circle"] = "rbxassetid://7733673056",
    ["arrow-left-right"] = "rbxassetid://8997382869",
    ["arrow-right"] = "rbxassetid://7733673345",
    ["arrow-right-circle"] = "rbxassetid://7733673229",
    ["arrow-up"] = "rbxassetid://7733673717",
    ["arrow-up-circle"] = "rbxassetid://7733673466",
    ["arrow-up-left"] = "rbxassetid://7733673539",
    ["arrow-up-right"] = "rbxassetid://7733673646",
    ["asterisk"] = "rbxassetid://7733673800",
    ["at-sign"] = "rbxassetid://7733673907",
    ["award"] = "rbxassetid://7733673987",
    ["axe"] = "rbxassetid://7733674079",
    ["banknote"] = "rbxassetid://7733674153",
    ["bar-chart"] = "rbxassetid://7733674319",
    ["bar-chart-2"] = "rbxassetid://7733674239",
    ["battery"] = "rbxassetid://7733674820",
    ["battery-charging"] = "rbxassetid://7733674402",
    ["battery-full"] = "rbxassetid://7733674503",
    ["battery-low"] = "rbxassetid://7733674589",
    ["battery-medium"] = "rbxassetid://7733674731",
    ["beaker"] = "rbxassetid://7733674922",
    ["bell"] = "rbxassetid://7733911828",
    ["bell-minus"] = "rbxassetid://7733675028",
    ["bell-off"] = "rbxassetid://7733675107",
    ["bell-plus"] = "rbxassetid://7733675181",
    ["bell-ring"] = "rbxassetid://7733675275",
    ["bike"] = "rbxassetid://7733678330",
    ["binary"] = "rbxassetid://7733678388",
    ["bluetooth"] = "rbxassetid://7733687147",
    ["bluetooth-connected"] = "rbxassetid://7734110952",
    ["bluetooth-off"] = "rbxassetid://7733914252",
    ["bluetooth-searching"] = "rbxassetid://7733914320",
    ["bold"] = "rbxassetid://7733687211",
    ["book"] = "rbxassetid://7733914390",
    ["book-open"] = "rbxassetid://7733687281",
    ["bookmark"] = "rbxassetid://7733692043",
    ["bookmark-minus"] = "rbxassetid://7733689754",
    ["bookmark-plus"] = "rbxassetid://7734111084",
    ["bot"] = "rbxassetid://7733916988",
    ["box"] = "rbxassetid://7733917120",
    ["box-select"] = "rbxassetid://7733696665",
    ["briefcase"] = "rbxassetid://7733919017",
    ["brush"] = "rbxassetid://7733701455",
    ["bug"] = "rbxassetid://7733701545",
    ["building"] = "rbxassetid://7733701625",
    ["bus"] = "rbxassetid://7733701715",
    ["calculator"] = "rbxassetid://7733919105",
    ["calendar"] = "rbxassetid://7733919198",
    ["camera"] = "rbxassetid://7733708692",
    ["camera-off"] = "rbxassetid://7733919260",
    ["car"] = "rbxassetid://7733708835",
    ["carrot"] = "rbxassetid://8997382987",
    ["cast"] = "rbxassetid://7733919326",
    ["charge"] = "rbxassetid://8997383136",
    ["check"] = "rbxassetid://7733715400",
    ["check-circle"] = "rbxassetid://7733919427",
    ["check-circle-2"] = "rbxassetid://7733710700",
    ["check-square"] = "rbxassetid://7733919526",
    ["chevron-down"] = "rbxassetid://7733717447",
    ["chevron-first"] = "rbxassetid://8997383275",
    ["chevron-last"] = "rbxassetid://8997383390",
    ["chevron-left"] = "rbxassetid://7733717651",
    ["chevron-right"] = "rbxassetid://7733717755",
    ["chevron-up"] = "rbxassetid://7733919605",
    ["chevrons-down"] = "rbxassetid://7733720604",
    ["chevrons-down-up"] = "rbxassetid://7733720483",
    ["chevrons-left"] = "rbxassetid://7733720701",
    ["chevrons-right"] = "rbxassetid://7733919682",
    ["chevrons-up"] = "rbxassetid://7733723433",
    ["chevrons-up-down"] = "rbxassetid://7733723321",
    ["chrome"] = "rbxassetid://7733919783",
    ["circle"] = "rbxassetid://7733919881",
    ["circle-slashed"] = "rbxassetid://8997383530",
    ["clipboard"] = "rbxassetid://7733734762",
    ["clipboard-check"] = "rbxassetid://7733919947",
    ["clipboard-copy"] = "rbxassetid://7733920037",
    ["clipboard-list"] = "rbxassetid://7733920117",
    ["clipboard-x"] = "rbxassetid://7733734668",
    ["clock"] = "rbxassetid://7733734848",
    ["clock-1"] = "rbxassetid://8997383694",
    ["clock-10"] = "rbxassetid://8997383876",
    ["clock-11"] = "rbxassetid://8997384034",
    ["clock-12"] = "rbxassetid://8997384150",
    ["clock-2"] = "rbxassetid://8997384295",
    ["clock-3"] = "rbxassetid://8997384456",
    ["clock-4"] = "rbxassetid://8997384603",
    ["clock-5"] = "rbxassetid://8997384798",
    ["clock-6"] = "rbxassetid://8997384977",
    ["clock-7"] = "rbxassetid://8997385147",
    ["clock-8"] = "rbxassetid://8997385352",
    ["clock-9"] = "rbxassetid://8997385485",
    ["cloud"] = "rbxassetid://7733746980",
    ["cloud-drizzle"] = "rbxassetid://7733920226",
    ["cloud-fog"] = "rbxassetid://7733920317",
    ["cloud-hail"] = "rbxassetid://7733920444",
    ["cloud-lightning"] = "rbxassetid://7733741741",
    ["cloud-moon"] = "rbxassetid://7733920519",
    ["cloud-off"] = "rbxassetid://7733745572",
    ["cloud-rain"] = "rbxassetid://7733746651",
    ["cloud-rain-wind"] = "rbxassetid://7733746456",
    ["cloud-snow"] = "rbxassetid://7733746798",
    ["cloud-sun"] = "rbxassetid://7733746880",
    ["cloudy"] = "rbxassetid://7733747106",
    ["clover"] = "rbxassetid://7733747233",
    ["code"] = "rbxassetid://7733749837",
    ["code-2"] = "rbxassetid://7733920644",
    ["codepen"] = "rbxassetid://7733920768",
    ["codesandbox"] = "rbxassetid://7733752575",
    ["coffee"] = "rbxassetid://7733752630",
    ["coins"] = "rbxassetid://7743866529",
    ["columns"] = "rbxassetid://7733757178",
    ["command"] = "rbxassetid://7733924046",
    ["compass"] = "rbxassetid://7733924216",
    ["contact"] = "rbxassetid://7743866666",
    ["contrast"] = "rbxassetid://7733764005",
    ["cookie"] = "rbxassetid://8997385628",
    ["copy"] = "rbxassetid://7733764083",
    ["copyleft"] = "rbxassetid://7733764196",
    ["copyright"] = "rbxassetid://7733764275",
    ["corner-down-left"] = "rbxassetid://7733764327",
    ["corner-down-right"] = "rbxassetid://7733764385",
    ["corner-left-down"] = "rbxassetid://7733764448",
    ["corner-left-up"] = "rbxassetid://7733764536",
    ["corner-right-down"] = "rbxassetid://7733764605",
    ["corner-right-up"] = "rbxassetid://7733764680",
    ["corner-up-left"] = "rbxassetid://7733764800",
    ["corner-up-right"] = "rbxassetid://7733764915",
    ["cpu"] = "rbxassetid://7733765045",
    ["crop"] = "rbxassetid://7733765140",
    ["cross"] = "rbxassetid://7733765224",
    ["crosshair"] = "rbxassetid://7733765307",
    ["crown"] = "rbxassetid://7733765398",
    ["currency"] = "rbxassetid://7733765592",
    ["database"] = "rbxassetid://7743866778",
    ["delete"] = "rbxassetid://7733768142",
    ["divide"] = "rbxassetid://7733769365",
    ["divide-circle"] = "rbxassetid://7733769152",
    ["divide-square"] = "rbxassetid://7733769261",
    ["dollar-sign"] = "rbxassetid://7733770599",
    ["download"] = "rbxassetid://7733770755",
    ["download-cloud"] = "rbxassetid://7733770689",
    ["dribbble"] = "rbxassetid://7733770843",
    ["droplet"] = "rbxassetid://7733770982",
    ["droplets"] = "rbxassetid://7733771078",
    ["drumstick"] = "rbxassetid://8997385789",
    ["edit"] = "rbxassetid://7733771472",
    ["edit-2"] = "rbxassetid://7733771217",
    ["edit-3"] = "rbxassetid://7733771361",
    ["egg"] = "rbxassetid://8997385940",
    ["electricity"] = "rbxassetid://7733771628",
    ["electricity-off"] = "rbxassetid://7733771563",
    ["equal"] = "rbxassetid://7733771811",
    ["equal-not"] = "rbxassetid://7733771726",
    ["euro"] = "rbxassetid://7733771891",
    ["expand"] = "rbxassetid://7733771982",
    ["external-link"] = "rbxassetid://7743866903",
    ["eye"] = "rbxassetid://7733774602",
    ["eye-off"] = "rbxassetid://7733774495",
    ["fast-forward"] = "rbxassetid://7743867090",
    ["feather"] = "rbxassetid://7733777166",
    ["figma"] = "rbxassetid://7743867310",
    ["file"] = "rbxassetid://7733793319",
    ["file-check"] = "rbxassetid://7733779668",
    ["file-check-2"] = "rbxassetid://7733779610",
    ["file-code"] = "rbxassetid://7733779730",
    ["file-digit"] = "rbxassetid://7733935829",
    ["file-input"] = "rbxassetid://7733935917",
    ["file-minus"] = "rbxassetid://7733936115",
    ["file-minus-2"] = "rbxassetid://7733936010",
    ["file-output"] = "rbxassetid://7733788742",
    ["file-plus"] = "rbxassetid://7733788885",
    ["file-plus-2"] = "rbxassetid://7733788816",
    ["file-search"] = "rbxassetid://7733788966",
    ["file-text"] = "rbxassetid://7733789088",
    ["file-x"] = "rbxassetid://7733938136",
    ["file-x-2"] = "rbxassetid://7743867554",
    ["files"] = "rbxassetid://7743867811",
    ["film"] = "rbxassetid://7733942579",
    ["filter"] = "rbxassetid://7733798407",
    ["flag"] = "rbxassetid://7733798691",
    ["flag-triangle-left"] = "rbxassetid://7733798509",
    ["flag-triangle-right"] = "rbxassetid://7733798634",
    ["flame"] = "rbxassetid://7733798747",
    ["flashlight"] = "rbxassetid://7733798851",
    ["flashlight-off"] = "rbxassetid://7733798799",
    ["flask-conical"] = "rbxassetid://7733798901",
    ["flask-round"] = "rbxassetid://7733798957",
    ["folder"] = "rbxassetid://7733799185",
    ["folder-minus"] = "rbxassetid://7733799022",
    ["folder-open"] = "rbxassetid://8997386062",
    ["folder-plus"] = "rbxassetid://7733799092",
    ["form-input"] = "rbxassetid://7733799275",
    ["forward"] = "rbxassetid://7733799371",
    ["framer"] = "rbxassetid://7733799486",
    ["frown"] = "rbxassetid://7733799591",
    ["function-square"] = "rbxassetid://7733799682",
    ["gamepad"] = "rbxassetid://7733799901",
    ["gamepad-2"] = "rbxassetid://7733799795",
    ["gauge"] = "rbxassetid://7733799969",
    ["gavel"] = "rbxassetid://7733800044",
    ["gem"] = "rbxassetid://7733942651",
    ["ghost"] = "rbxassetid://7743868000",
    ["gift"] = "rbxassetid://7733946818",
    ["gift-card"] = "rbxassetid://7733945018",
    ["git-branch"] = "rbxassetid://7733949149",
    ["git-branch-plus"] = "rbxassetid://7743868200",
    ["git-commit"] = "rbxassetid://7743868360",
    ["git-merge"] = "rbxassetid://7733952195",
    ["git-pull-request"] = "rbxassetid://7733952287",
    ["github"] = "rbxassetid://7733954058",
    ["gitlab"] = "rbxassetid://7733954246",
    ["glasses"] = "rbxassetid://7733954403",
    ["globe"] = "rbxassetid://7733954760",
    ["globe-2"] = "rbxassetid://7733954611",
    ["grab"] = "rbxassetid://7733954884",
    ["graduation-cap"] = "rbxassetid://7733955058",
    ["grid"] = "rbxassetid://7733955179",
    ["grip-horizontal"] = "rbxassetid://7733955302",
    ["grip-vertical"] = "rbxassetid://7733955410",
    ["hammer"] = "rbxassetid://7733955511",
    ["hand"] = "rbxassetid://7733955740",
    ["hand-metal"] = "rbxassetid://7733955664",
    ["hard-drive"] = "rbxassetid://7733955793",
    ["hard-hat"] = "rbxassetid://7733955850",
    ["hash"] = "rbxassetid://7733955906",
    ["haze"] = "rbxassetid://7733955969",
    ["headphones"] = "rbxassetid://7733956063",
    ["heart"] = "rbxassetid://7733956134",
    ["help-circle"] = "rbxassetid://7733956210",
    ["hexagon"] = "rbxassetid://7743868527",
    ["highlighter"] = "rbxassetid://7743868648",
    ["history"] = "rbxassetid://7733960880",
    ["home"] = "rbxassetid://7733960981",
    ["image"] = "rbxassetid://7733964126",
    ["image-minus"] = "rbxassetid://7733963797",
    ["image-off"] = "rbxassetid://7733963907",
    ["image-plus"] = "rbxassetid://7733964016",
    ["import"] = "rbxassetid://7733964240",
    ["inbox"] = "rbxassetid://7733964370",
    ["indent"] = "rbxassetid://7733964452",
    ["indian-rupee"] = "rbxassetid://7733964536",
    ["infinity"] = "rbxassetid://7733964640",
    ["info"] = "rbxassetid://7733964719",
    ["inspect"] = "rbxassetid://7733964808",
    ["italic"] = "rbxassetid://7733964917",
    ["jersey-pound"] = "rbxassetid://7733965029",
    ["key"] = "rbxassetid://7733965118",
    ["landmark"] = "rbxassetid://7733965184",
    ["languages"] = "rbxassetid://7733965249",
    ["laptop"] = "rbxassetid://7733965386",
    ["laptop-2"] = "rbxassetid://7733965313",
    ["lasso"] = "rbxassetid://7733967892",
    ["lasso-select"] = "rbxassetid://7743868832",
    ["layers"] = "rbxassetid://7743868936",
    ["layout"] = "rbxassetid://7733970543",
    ["layout-dashboard"] = "rbxassetid://7733970318",
    ["layout-grid"] = "rbxassetid://7733970390",
    ["layout-list"] = "rbxassetid://7733970442",
    ["layout-template"] = "rbxassetid://7733970494",
    ["library"] = "rbxassetid://7743869054",
    ["life-buoy"] = "rbxassetid://7733973479",
    ["lightbulb"] = "rbxassetid://7733975185",
    ["lightbulb-off"] = "rbxassetid://7733975123",
    ["link"] = "rbxassetid://7733978098",
    ["link-2"] = "rbxassetid://7743869163",
    ["link-2-off"] = "rbxassetid://7733975283",
    ["list"] = "rbxassetid://7743869612",
    ["list-checks"] = "rbxassetid://7743869317",
    ["list-minus"] = "rbxassetid://7733980795",
    ["list-ordered"] = "rbxassetid://7743869411",
    ["list-plus"] = "rbxassetid://7733984995",
    ["list-x"] = "rbxassetid://7743869517",
    ["loader"] = "rbxassetid://7733992358",
    ["loader-2"] = "rbxassetid://7733989869",
    ["locate"] = "rbxassetid://7733992469",
    ["locate-fixed"] = "rbxassetid://7733992424",
    ["lock"] = "rbxassetid://7733992528",
    ["log-in"] = "rbxassetid://7733992604",
    ["log-out"] = "rbxassetid://7733992677",
    ["mail"] = "rbxassetid://7733992732",
    ["map"] = "rbxassetid://7733992829",
    ["map-pin"] = "rbxassetid://7733992789",
    ["maximize"] = "rbxassetid://7733992982",
    ["maximize-2"] = "rbxassetid://7733992901",
    ["megaphone"] = "rbxassetid://7733993049",
    ["meh"] = "rbxassetid://7733993147",
    ["menu"] = "rbxassetid://7733993211",
    ["message-circle"] = "rbxassetid://7733993311",
    ["message-square"] = "rbxassetid://7733993369",
    ["mic"] = "rbxassetid://7743869805",
    ["mic-off"] = "rbxassetid://7743869714",
    ["minimize"] = "rbxassetid://7733997941",
    ["minimize-2"] = "rbxassetid://7733997870",
    ["minus"] = "rbxassetid://7734000129",
    ["minus-circle"] = "rbxassetid://7733998053",
    ["minus-square"] = "rbxassetid://7743869899",
    ["monitor"] = "rbxassetid://7734002839",
    ["monitor-off"] = "rbxassetid://7734000184",
    ["monitor-speaker"] = "rbxassetid://7743869988",
    ["moon"] = "rbxassetid://7743870134",
    ["more-horizontal"] = "rbxassetid://7734006080",
    ["more-vertical"] = "rbxassetid://7734006187",
    ["mountain"] = "rbxassetid://7734008868",
    ["mountain-snow"] = "rbxassetid://7743870286",
    ["mouse-pointer"] = "rbxassetid://7743870392",
    ["mouse-pointer-2"] = "rbxassetid://7734010405",
    ["mouse-pointer-click"] = "rbxassetid://7734010488",
    ["move"] = "rbxassetid://7743870731",
    ["move-diagonal"] = "rbxassetid://7743870505",
    ["move-diagonal-2"] = "rbxassetid://7734013178",
    ["move-horizontal"] = "rbxassetid://7734016210",
    ["move-vertical"] = "rbxassetid://7743870608",
    ["music"] = "rbxassetid://7734020554",
    ["navigation"] = "rbxassetid://7734020989",
    ["navigation-2"] = "rbxassetid://7734020942",
    ["network"] = "rbxassetid://7734021047",
    ["no_entry"] = "rbxassetid://7734021118",
    ["octagon"] = "rbxassetid://7734021165",
    ["on-charge"] = "rbxassetid://7734021231",
    ["option"] = "rbxassetid://7734021300",
    ["outdent"] = "rbxassetid://7734021384",
    ["package"] = "rbxassetid://7734021469",
    ["package-check"] = "rbxassetid://8997386143",
    ["package-minus"] = "rbxassetid://8997386266",
    ["package-plus"] = "rbxassetid://8997386355",
    ["package-search"] = "rbxassetid://8997386448",
    ["package-x"] = "rbxassetid://8997386545",
    ["palette"] = "rbxassetid://7734021595",
    ["paperclip"] = "rbxassetid://7734021680",
    ["pause"] = "rbxassetid://7734021897",
    ["pause-circle"] = "rbxassetid://7734021767",
    ["pause-octagon"] = "rbxassetid://7734021827",
    ["pen-tool"] = "rbxassetid://7734022041",
    ["pencil"] = "rbxassetid://7734022107",
    ["percent"] = "rbxassetid://7743870852",
    ["person-standing"] = "rbxassetid://7743871002",
    ["phone"] = "rbxassetid://7734032056",
    ["phone-call"] = "rbxassetid://7734027264",
    ["phone-forwarded"] = "rbxassetid://7734027345",
    ["phone-incoming"] = "rbxassetid://7743871120",
    ["phone-missed"] = "rbxassetid://7734029465",
    ["phone-off"] = "rbxassetid://7734029534",
    ["phone-outgoing"] = "rbxassetid://7743871253",
    ["pie-chart"] = "rbxassetid://7734034378",
    ["piggy-bank"] = "rbxassetid://7734034513",
    ["pin"] = "rbxassetid://8997386648",
    ["pipette"] = "rbxassetid://7743871384",
    ["plane"] = "rbxassetid://7734037723",
    ["play"] = "rbxassetid://7743871480",
    ["play-circle"] = "rbxassetid://7734037784",
    ["plus"] = "rbxassetid://7734042071",
    ["plus-circle"] = "rbxassetid://7734040271",
    ["plus-square"] = "rbxassetid://7734040369",
    ["pocket"] = "rbxassetid://7734042139",
    ["podcast"] = "rbxassetid://7734042234",
    ["pointer"] = "rbxassetid://7734042307",
    ["pound-sterling"] = "rbxassetid://7734042354",
    ["power"] = "rbxassetid://7734042493",
    ["power-off"] = "rbxassetid://7734042423",
    ["printer"] = "rbxassetid://7734042580",
    ["qr-code"] = "rbxassetid://7743871575",
    ["quote"] = "rbxassetid://7734045100",
    ["radio"] = "rbxassetid://7743871662",
    ["radio-receiver"] = "rbxassetid://7734045155",
    ["redo"] = "rbxassetid://7743871739",
    ["refresh-ccw"] = "rbxassetid://7734050715",
    ["refresh-cw"] = "rbxassetid://7734051052",
    ["regex"] = "rbxassetid://7734051188",
    ["repeat"] = "rbxassetid://7734051454",
    ["repeat-1"] = "rbxassetid://7734051342",
    ["reply"] = "rbxassetid://7734051594",
    ["reply-all"] = "rbxassetid://7734051524",
    ["rewind"] = "rbxassetid://7734051670",
    ["rocking-chair"] = "rbxassetid://7734051769",
    ["rotate-ccw"] = "rbxassetid://7734051861",
    ["rotate-cw"] = "rbxassetid://7734051957",
    ["rss"] = "rbxassetid://7734052075",
    ["ruler"] = "rbxassetid://7734052157",
    ["russian-ruble"] = "rbxassetid://7734052248",
    ["save"] = "rbxassetid://7734052335",
    ["scale"] = "rbxassetid://7734052454",
    ["scan"] = "rbxassetid://8997386861",
    ["scan-line"] = "rbxassetid://8997386772",
    ["scissors"] = "rbxassetid://7734052570",
    ["screen-share"] = "rbxassetid://7734052814",
    ["screen-share-off"] = "rbxassetid://7734052653",
    ["search"] = "rbxassetid://7734052925",
    ["send"] = "rbxassetid://7734053039",
    ["separator-horizontal"] = "rbxassetid://7734053146",
    ["separator-vertical"] = "rbxassetid://7734053213",
    ["server"] = "rbxassetid://7734053426",
    ["server-crash"] = "rbxassetid://7734053281",
    ["server-off"] = "rbxassetid://7734053361",
    ["settings"] = "rbxassetid://7734053495",
    ["settings-2"] = "rbxassetid://8997386997",
    ["share"] = "rbxassetid://7734053697",
    ["share-2"] = "rbxassetid://7734053595",
    ["sheet"] = "rbxassetid://7743871876",
    ["shield"] = "rbxassetid://7734056608",
    ["shield-alert"] = "rbxassetid://7734056326",
    ["shield-check"] = "rbxassetid://7734056411",
    ["shield-close"] = "rbxassetid://7734056470",
    ["shield-off"] = "rbxassetid://7734056540",
    ["shirt"] = "rbxassetid://7734056672",
    ["shopping-bag"] = "rbxassetid://7734056747",
    ["shopping-cart"] = "rbxassetid://7734056813",
    ["shovel"] = "rbxassetid://7734056878",
    ["shrink"] = "rbxassetid://7734056971",
    ["shuffle"] = "rbxassetid://7734057059",
    ["sidebar"] = "rbxassetid://7734058260",
    ["sidebar-close"] = "rbxassetid://7734058092",
    ["sidebar-open"] = "rbxassetid://7734058165",
    ["sigma"] = "rbxassetid://7734058345",
    ["signal"] = "rbxassetid://8997387546",
    ["signal-high"] = "rbxassetid://8997387110",
    ["signal-low"] = "rbxassetid://8997387189",
    ["signal-medium"] = "rbxassetid://8997387319",
    ["signal-zero"] = "rbxassetid://8997387434",
    ["skip-back"] = "rbxassetid://7734058404",
    ["skip-forward"] = "rbxassetid://7734058495",
    ["skull"] = "rbxassetid://7734058599",
    ["slash"] = "rbxassetid://8997387644",
    ["sliders"] = "rbxassetid://7734058803",
    ["smartphone"] = "rbxassetid://7734058979",
    ["smartphone-charging"] = "rbxassetid://7734058894",
    ["smile"] = "rbxassetid://7734059095",
    ["snowflake"] = "rbxassetid://7734059180",
    ["sort-asc"] = "rbxassetid://7734060715",
    ["sort-desc"] = "rbxassetid://7743871973",
    ["speaker"] = "rbxassetid://7734063416",
    ["sprout"] = "rbxassetid://7743872071",
    ["square"] = "rbxassetid://7743872181",
    ["star"] = "rbxassetid://7734068321",
    ["star-half"] = "rbxassetid://7734068258",
    ["stop-circle"] = "rbxassetid://7734068379",
    ["stretch-horizontal"] = "rbxassetid://8997387754",
    ["stretch-vertical"] = "rbxassetid://8997387862",
    ["strikethrough"] = "rbxassetid://7734068425",
    ["subscript"] = "rbxassetid://8997387937",
    ["sun"] = "rbxassetid://7734068495",
    ["sunrise"] = "rbxassetid://7743872365",
    ["sunset"] = "rbxassetid://7734070982",
    ["superscript"] = "rbxassetid://8997388036",
    ["swiss-franc"] = "rbxassetid://7734071038",
    ["switch-camera"] = "rbxassetid://7743872492",
    ["table"] = "rbxassetid://7734073253",
    ["tablet"] = "rbxassetid://7743872620",
    ["tag"] = "rbxassetid://7734075797",
    ["target"] = "rbxassetid://7743872758",
    ["tent"] = "rbxassetid://7734078943",
    ["terminal"] = "rbxassetid://7743872929",
    ["terminal-square"] = "rbxassetid://7734079055",
    ["text-cursor"] = "rbxassetid://8997388195",
    ["text-cursor-input"] = "rbxassetid://8997388094",
    ["thermometer"] = "rbxassetid://7734084149",
    ["thermometer-snowflake"] = "rbxassetid://7743873074",
    ["thermometer-sun"] = "rbxassetid://7734084018",
    ["thumbs-down"] = "rbxassetid://7734084236",
    ["thumbs-up"] = "rbxassetid://7743873212",
    ["ticket"] = "rbxassetid://7734086558",
    ["timer"] = "rbxassetid://7743873443",
    ["timer-off"] = "rbxassetid://8997388325",
    ["timer-reset"] = "rbxassetid://7743873336",
    ["toggle-left"] = "rbxassetid://7734091286",
    ["toggle-right"] = "rbxassetid://7743873539",
    ["tornado"] = "rbxassetid://7743873633",
    ["trash"] = "rbxassetid://7743873871",
    ["trash-2"] = "rbxassetid://7743873772",
    ["trello"] = "rbxassetid://7743873996",
    ["trending-down"] = "rbxassetid://7743874143",
    ["trending-up"] = "rbxassetid://7743874262",
    ["triangle"] = "rbxassetid://7743874367",
    ["truck"] = "rbxassetid://7743874482",
    ["tv"] = "rbxassetid://7743874674",
    ["tv-2"] = "rbxassetid://7743874599",
    ["type"] = "rbxassetid://7743874740",
    ["umbrella"] = "rbxassetid://7743874820",
    ["underline"] = "rbxassetid://7743874904",
    ["undo"] = "rbxassetid://7743874974",
    ["unlink"] = "rbxassetid://7743875149",
    ["unlink-2"] = "rbxassetid://7743875069",
    ["unlock"] = "rbxassetid://7743875263",
    ["upload"] = "rbxassetid://7743875428",
    ["upload-cloud"] = "rbxassetid://7743875358",
    ["user"] = "rbxassetid://7743875962",
    ["user-check"] = "rbxassetid://7743875503",
    ["user-minus"] = "rbxassetid://7743875629",
    ["user-plus"] = "rbxassetid://7743875759",
    ["user-x"] = "rbxassetid://7743875879",
    ["users"] = "rbxassetid://7743876054",
    ["verified"] = "rbxassetid://7743876142",
    ["vibrate"] = "rbxassetid://7743876302",
    ["video"] = "rbxassetid://7743876610",
    ["video-off"] = "rbxassetid://7743876466",
    ["view"] = "rbxassetid://7743876754",
    ["voicemail"] = "rbxassetid://7743876916",
    ["volume"] = "rbxassetid://7743877487",
    ["volume-1"] = "rbxassetid://7743877081",
    ["volume-2"] = "rbxassetid://7743877250",
    ["volume-x"] = "rbxassetid://7743877381",
    ["wallet"] = "rbxassetid://7743877573",
    ["wand"] = "rbxassetid://8997388430",
    ["watch"] = "rbxassetid://7743877668",
    ["webcam"] = "rbxassetid://7743877896",
    ["wifi"] = "rbxassetid://7743878148",
    ["wifi-off"] = "rbxassetid://7743878056",
    ["wind"] = "rbxassetid://7743878264",
    ["wrap-text"] = "rbxassetid://8997388548",
    ["wrench"] = "rbxassetid://7743878358",
    ["x"] = "rbxassetid://7743878857",
    ["x-circle"] = "rbxassetid://7743878496",
    ["x-octagon"] = "rbxassetid://7743878618",
    ["x-square"] = "rbxassetid://7743878737",
    ["zoom-in"] = "rbxassetid://7743878977",
    ["zoom-out"] = "rbxassetid://7743879082",
}

Icons.Aliases = {
    close  = "x",
    exit   = "x",
    add    = "plus",
    remove = "minus",
    done   = "check",
    accept = "check",
    cancel = "x",
    gear   = "settings",
    cog    = "settings",
    house  = "home",
    config = "settings",
    world  = "globe",
    chat   = "message-square",
    profile= "user",
    account= "user",
    discord= "message-circle",
    download_icon = "download",
    reload = "refresh-cw",
    collapse = "chevron-left",
    expand   = "chevron-right",
}

local function resolveIcon(input: any): string?
    if input == nil or input == "" then return nil end
    local t = typeof(input)
    if t == "number" then
        return "rbxassetid://" .. tostring(input)
    end
    if t == "string" then
        -- Already an asset URL or image id string.
        if input:sub(1, 13) == "rbxassetid://" or input:sub(1, 11) == "rbxasset://" or input:sub(1, 7) == "http://" or input:sub(1, 8) == "https://" then
            return input
        end
        -- Numeric string.
        if tonumber(input) then
            return "rbxassetid://" .. input
        end
        -- Lookup by name (then alias).
        if Icons[input] then return Icons[input] end
        local key = input:lower()
        if Icons[key] then return Icons[key] end
        local alias = Icons.Aliases[key]
        if alias and Icons[alias] then return Icons[alias] end
    end
    return nil
end

Omega._Icons = Icons
Omega._ResolveIcon = resolveIcon

-- Expose for developers who want to register extra icons.
function Omega.RegisterIcon(_, name: string, assetId: string | number)
    local resolved = resolveIcon(assetId) or tostring(assetId)
    Icons[name:lower()] = resolved
end

function Omega.GetIcon(_, name: string): string?
    return resolveIcon(name)
end

-- ============================================================================
-- SECTION 5: THEME ENGINE
-- ============================================================================
-- A centralized, reactive palette. Components subscribe to theme changes and
-- repaint in place, so switching themes never rebuilds the interface.

local Themes = {}

local BLACK = Color3.new(0, 0, 0)
local WHITE = Color3.new(1, 1, 1)

-- Build a full theme from a handful of base colours. Anything not supplied is
-- derived, so a custom theme only needs Background + Accent to look right.
local function mkTheme(name: string, o: {[string]: any}): {[string]: any}
    local bg      = o.Background or Color3.fromRGB(9, 9, 13)
    local accent  = o.Accent or Color3.fromRGB(139, 92, 246)
    local light   = o.Light == true
    local mix     = light and BLACK or WHITE

    local t = {
        Name          = name,
        Light         = light,
        Background    = bg,
        Sidebar       = o.Sidebar   or bg:Lerp(mix, 0.025),
        Component     = o.Component or bg:Lerp(mix, 0.055),
        CardTop       = o.CardTop   or bg:Lerp(mix, 0.075),
        Secondary     = o.Secondary or bg:Lerp(mix, 0.02),
        Elevated      = o.Elevated  or bg:Lerp(mix, 0.07),
        Border        = o.Border    or bg:Lerp(mix, 0.13),
        BorderSubtle  = o.BorderSubtle or bg:Lerp(mix, 0.08),
        BorderLight   = o.BorderLight  or bg:Lerp(mix, 0.22),

        Accent        = accent,
        AccentHover   = o.AccentHover or accent:Lerp(WHITE, 0.22),
        AccentDark    = o.AccentDark  or accent:Lerp(BLACK, 0.38),
        AccentMuted   = o.AccentMuted or bg:Lerp(accent, 0.22),
        AccentText    = o.AccentText  or WHITE,

        Text          = o.Text          or (light and Color3.fromRGB(20, 20, 28) or Color3.fromRGB(246, 246, 250)),
        TextSecondary = o.TextSecondary or (light and Color3.fromRGB(70, 70, 86) or Color3.fromRGB(196, 196, 212)),
        TextMuted     = o.TextMuted     or (light and Color3.fromRGB(120, 120, 138) or Color3.fromRGB(128, 128, 148)),
        TextDisabled  = o.TextDisabled  or (light and Color3.fromRGB(175, 175, 188) or Color3.fromRGB(78, 78, 92)),

        Success       = o.Success or Color3.fromRGB(34, 197, 94),
        Warning       = o.Warning or Color3.fromRGB(245, 158, 11),
        Error         = o.Error   or Color3.fromRGB(239, 68, 68),
        Info          = o.Info    or Color3.fromRGB(59, 130, 246),

        Hover         = o.Hover    or bg:Lerp(mix, 0.09),
        Pressed       = o.Pressed  or bg:Lerp(mix, 0.12),
        Selected      = o.Selected or bg:Lerp(accent, 0.2),
        Scrollbar     = o.Scrollbar or bg:Lerp(mix, 0.25),
        Shadow        = BLACK,
    }
    return t
end

Themes.Omega    = mkTheme("Omega",         { Background = Color3.fromRGB(9, 9, 13),   Accent = Color3.fromRGB(139, 92, 246) })
Themes.AMOLED   = mkTheme("AMOLED Black",  { Background = Color3.fromRGB(0, 0, 0),    Accent = Color3.fromRGB(167, 139, 250), Sidebar = Color3.fromRGB(5, 5, 7) })
Themes.Dark     = mkTheme("Dark",          { Background = Color3.fromRGB(18, 18, 22), Accent = Color3.fromRGB(99, 102, 241) })
Themes.Midnight = mkTheme("Midnight Blue", { Background = Color3.fromRGB(7, 10, 20),  Accent = Color3.fromRGB(59, 130, 246) })
Themes.Crimson  = mkTheme("Crimson",       { Background = Color3.fromRGB(13, 8, 10),  Accent = Color3.fromRGB(239, 54, 84) })
Themes.Emerald  = mkTheme("Emerald",       { Background = Color3.fromRGB(7, 13, 11),  Accent = Color3.fromRGB(16, 205, 140) })
Themes.Ocean    = mkTheme("Ocean",         { Background = Color3.fromRGB(6, 12, 18),  Accent = Color3.fromRGB(14, 175, 235) })
Themes.Arctic   = mkTheme("Arctic",        { Background = Color3.fromRGB(16, 20, 28), Accent = Color3.fromRGB(125, 211, 252), AccentText = Color3.fromRGB(10, 20, 30) })
Themes.Light    = mkTheme("Light",         { Background = Color3.fromRGB(244, 245, 249), Accent = Color3.fromRGB(124, 58, 237), Light = true,
                                             Component = Color3.fromRGB(255, 255, 255), CardTop = Color3.fromRGB(255, 255, 255),
                                             Sidebar = Color3.fromRGB(236, 237, 243), Secondary = Color3.fromRGB(240, 241, 246) })
Themes.Rose     = mkTheme("Rose",          { Background = Color3.fromRGB(14, 9, 12),  Accent = Color3.fromRGB(244, 114, 182) })
Themes.Gold     = mkTheme("Gold",          { Background = Color3.fromRGB(13, 11, 7),  Accent = Color3.fromRGB(245, 185, 30), AccentText = Color3.fromRGB(25, 18, 5) })
Themes.Graphite = mkTheme("Graphite",      { Background = Color3.fromRGB(16, 16, 18), Accent = Color3.fromRGB(210, 210, 220), AccentText = Color3.fromRGB(16, 16, 18) })
Themes.Synthwave= mkTheme("Synthwave",     { Background = Color3.fromRGB(17, 9, 28),  Accent = Color3.fromRGB(255, 84, 158) })
Themes.Nord     = mkTheme("Nord",          { Background = Color3.fromRGB(30, 34, 40), Accent = Color3.fromRGB(136, 192, 208), AccentText = Color3.fromRGB(22, 26, 31) })
Themes.Ember    = mkTheme("Ember",         { Background = Color3.fromRGB(17, 11, 7),  Accent = Color3.fromRGB(250, 115, 45) })
Themes.Mocha    = mkTheme("Mocha",         { Background = Color3.fromRGB(24, 18, 13), Accent = Color3.fromRGB(205, 165, 112) })
Themes.Acid     = mkTheme("Acid",          { Background = Color3.fromRGB(9, 12, 6),   Accent = Color3.fromRGB(163, 230, 53), AccentText = Color3.fromRGB(15, 20, 5) })
Themes.Sakura   = mkTheme("Sakura",        { Background = Color3.fromRGB(21, 13, 17), Accent = Color3.fromRGB(255, 148, 180) })
Themes.Bubblegum= mkTheme("Bubblegum",     { Background = Color3.fromRGB(246, 241, 245), Accent = Color3.fromRGB(224, 76, 145), Light = true,
                                             Component = Color3.fromRGB(255, 255, 255), CardTop = Color3.fromRGB(255, 255, 255),
                                             Sidebar = Color3.fromRGB(238, 231, 237), Secondary = Color3.fromRGB(242, 236, 241) })

Omega._MakeTheme = mkTheme

-- ----- Theme manager -----
local ThemeManager = {}
ThemeManager.__index = ThemeManager

function ThemeManager.new()
    local self = setmetatable({
        _presets = Util.deepCopy(Themes),
        _custom  = {},
        _current = Util.deepCopy(Themes.Omega),
        _currentName = "Omega",
        _listeners = {},  -- array of fn(theme)
    }, ThemeManager)
    return self
end

function ThemeManager:GetCurrent() return self._current end
function ThemeManager:GetCurrentName() return self._currentName end

function ThemeManager:List(): {string}
    local names = {}
    for k in pairs(self._presets) do table.insert(names, k) end
    for k in pairs(self._custom)  do table.insert(names, k) end
    table.sort(names)
    return names
end

function ThemeManager:Get(name: string): {[string]: any}?
    return self._custom[name] or self._presets[name]
end

function ThemeManager:_fire()
    for _, fn in ipairs(self._listeners) do
        local ok, err = pcall(fn, self._current)
        if not ok then warn("[Omega] Theme listener error: " .. tostring(err)) end
    end
end

function ThemeManager:Set(nameOrTable: any)
    local theme
    if type(nameOrTable) == "string" then
        theme = self:Get(nameOrTable)
        if not theme then
            warn("[Omega] Unknown theme: " .. tostring(nameOrTable))
            return
        end
        self._currentName = nameOrTable
    elseif type(nameOrTable) == "table" then
        theme = nameOrTable
        self._currentName = tostring(nameOrTable.Name or "Custom")
    else
        return
    end
    -- Replace fields in place so references held elsewhere remain valid.
    for k, v in pairs(theme) do self._current[k] = v end
    -- Clear keys that were in the previous theme but not in the new one.
    for k in pairs(self._current) do
        if theme[k] == nil and k ~= "Name" then
            -- keep structural shape; otherwise clear unknown keys
        end
    end
    self:_fire()
end

function ThemeManager:Patch(partial: {[string]: any})
    for k, v in pairs(partial) do
        self._current[k] = v
    end
    self:_fire()
end

function ThemeManager:OnChanged(fn: (any) -> ()): () -> ()
    table.insert(self._listeners, fn)
    return function()
        for i, v in ipairs(self._listeners) do
            if v == fn then table.remove(self._listeners, i); return end
        end
    end
end

function ThemeManager:RegisterCustom(name: string, theme: {[string]: any})
    local full = mkTheme(name, theme)
    for k, v in pairs(theme) do full[k] = v end
    full.Name = name
    self._custom[name] = full
end

function ThemeManager:RemoveCustom(name: string)
    self._custom[name] = nil
end

Omega._Themes       = Themes
Omega._ThemeManager = ThemeManager

-- ============================================================================
-- SECTION 6: UI PRIMITIVES (stroke/corner/padding/text helpers)
-- ============================================================================

local Prim = {}

function Prim.stroke(parent: Instance, color: Color3, thickness: number?): UIStroke
    local s = Instance.new("UIStroke")
    s.Color = color
    s.Thickness = thickness or 1
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.LineJoinMode = Enum.LineJoinMode.Round
    s.Parent = parent
    return s
end

function Prim.corner(parent: Instance, radius: number): UICorner
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = parent
    return c
end

function Prim.padding(parent: Instance, top: number, right: number?, bottom: number?, left: number?): UIPadding
    local p = Instance.new("UIPadding")
    p.PaddingTop    = UDim.new(0, top)
    p.PaddingRight  = UDim.new(0, right or top)
    p.PaddingBottom = UDim.new(0, bottom or top)
    p.PaddingLeft   = UDim.new(0, left or right or top)
    p.Parent = parent
    return p
end

function Prim.listLayout(parent: Instance, padding: number, horizontal: boolean?): UIListLayout
    local l = Instance.new("UIListLayout")
    l.FillDirection = if horizontal then Enum.FillDirection.Horizontal else Enum.FillDirection.Vertical
    l.Padding = UDim.new(0, padding)
    l.SortOrder = Enum.SortOrder.LayoutOrder
    l.Parent = parent
    return l
end

function Prim.gridLayout(parent: Instance, cellSize: UDim2, cellPadding: UDim2): UIGridLayout
    local g = Instance.new("UIGridLayout")
    g.CellSize = cellSize
    g.CellPadding = cellPadding
    g.SortOrder = Enum.SortOrder.LayoutOrder
    g.HorizontalAlignment = Enum.HorizontalAlignment.Left
    g.Parent = parent
    return g
end

-- Standard text label with Omega typography defaults.
function Prim.label(text: string, size: number?, font: EnumItem?): TextLabel
    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1
    l.Font = font or Enum.Font.Gotham
    l.TextSize = size or 13
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.TextYAlignment = Enum.TextYAlignment.Center
    l.Text = text
    l.TextTruncate = Enum.TextTruncate.AtEnd
    l.RichText = false
    return l
end

function Prim.image(assetId: string?, size: UDim2?): ImageLabel
    local i = Instance.new("ImageLabel")
    i.BackgroundTransparency = 1
    i.Image = assetId or ""
    i.Size = size or UDim2.fromOffset(16, 16)
    i.ScaleType = Enum.ScaleType.Fit
    return i
end

function Prim.scroller(canvas: UDim2?): ScrollingFrame
    local sf = Instance.new("ScrollingFrame")
    sf.BackgroundTransparency = 1
    sf.BorderSizePixel = 0
    sf.ScrollBarThickness = 2
    sf.ScrollBarImageColor3 = Color3.fromRGB(90, 90, 110)
    sf.ScrollBarImageTransparency = 0.25
    sf.CanvasSize = canvas or UDim2.fromScale(0, 0)
    sf.AutomaticCanvasSize = Enum.AutomaticSize.Y
    sf.ScrollingDirection = Enum.ScrollingDirection.Y
    sf.VerticalScrollBarInset = Enum.ScrollBarInset.None
    sf.ClipsDescendants = true
    return sf
end

-- Two-stop gradient. Colours are multiplied with the parent's colour, so
-- surfaces that use one keep BackgroundColor3 white and theme the gradient.
function Prim.gradient(parent: Instance, c0: Color3, c1: Color3, rotation: number?): UIGradient
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new(c0, c1)
    g.Rotation = rotation or 0
    g.Parent = parent
    return g
end

function Prim.setGradient(g: UIGradient, c0: Color3, c1: Color3)
    g.Color = ColorSequence.new(c0, c1)
end

-- Accent-tinted square holding an icon, used on rows, cards and the header.
function Prim.tile(iconId: string?, size: number, parent: Instance?): (Frame, ImageLabel, UIStroke)
    local tile = Instance.new("Frame")
    tile.Size = UDim2.fromOffset(size, size)
    tile.BorderSizePixel = 0
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, math.floor(size * 0.24)); c.Parent = tile
    local s = Instance.new("UIStroke"); s.Thickness = 1; s.Transparency = 0.55; s.Parent = tile
    local img = Instance.new("ImageLabel")
    img.BackgroundTransparency = 1
    img.AnchorPoint = Vector2.new(0.5, 0.5)
    img.Position = UDim2.fromScale(0.5, 0.5)
    img.Size = UDim2.fromOffset(math.floor(size * 0.56), math.floor(size * 0.56))
    img.Image = iconId or ""
    img.ScaleType = Enum.ScaleType.Fit
    img.Parent = tile
    if parent then tile.Parent = parent end
    return tile, img, s
end

-- Avatar headshot for any user. rbxthumb:// is resolved by the engine, so no
-- web request is needed and it always shows the player who is running Omega.
function Prim.headshot(userId: number, size: number?): string
    local px = size or 150
    return string.format("rbxthumb://type=AvatarHeadShot&id=%d&w=%d&h=%d", userId, px, px)
end

Omega._Prim = Prim

-- ============================================================================
-- SECTION 7: ANIMATION
-- ============================================================================

local Anim = {}
Anim.DefaultDuration = 0.15
Anim.DefaultEasing   = Enum.EasingStyle.Quad
Anim.DefaultDirection= Enum.EasingDirection.Out

function Anim.tween(instance: Instance, props: {[string]: any}, duration: number?, style: EnumItem?, direction: EnumItem?): Tween
    local info = TweenInfo.new(
        duration or Anim.DefaultDuration,
        style or Anim.DefaultEasing,
        direction or Anim.DefaultDirection
    )
    local tween = TweenService:Create(instance, info, props)
    tween:Play()
    return tween
end

Omega._Anim = Anim

-- ============================================================================
-- SECTION 8: CONFIGURATION MANAGER
-- ============================================================================
-- Stores and restores every component value identified by its Flag. A
-- persistence adapter decides where configs live (memory/file/DataStore).

local ConfigManager = {}
ConfigManager.__index = ConfigManager

local SchemaVersion = 1

-- Default in-memory adapter. Configs survive the session but not a rejoin.
-- Replace with a Roblox DataStore adapter (server-backed) to persist across
-- sessions. See OmegaUI_Docs.md for an example.
local function makeMemoryAdapter()
    local store = {}
    return {
        List = function() local names = {} for n in pairs(store) do table.insert(names, n) end table.sort(names) return names end,
        Load = function(_, name) return store[name] end,
        Save = function(_, name, data) store[name] = data return true end,
        Delete = function(_, name) store[name] = nil return true end,
        Rename = function(_, old, newName) if store[old] then store[newName] = store[old]; store[old] = nil return true end return false end,
    }
end

function ConfigManager.new(opts: {[string]: any}?)
    opts = opts or {}
    local self = setmetatable({
        _components = {},    -- flag -> { Get=fn, Set=fn, Reset=fn, Default=v }
        _adapter    = opts.Adapter or makeMemoryAdapter(),
        _defaultName= opts.Default or nil,
        _autoSave   = opts.AutoSave == true,
        _currentName= nil,
        _onLoaded   = {},
    }, ConfigManager)
    return self
end

function ConfigManager:SetAdapter(adapter) self._adapter = adapter end
function ConfigManager:GetAdapter() return self._adapter end

function ConfigManager:Register(flag: string, handlers: {Get: () -> any, Set: (any, boolean?) -> (), Reset: () -> ()?, Default: any})
    if not flag or flag == "" then return end
    if self._components[flag] then
        warn("[Omega] Duplicate config flag: " .. tostring(flag))
    end
    self._components[flag] = handlers
end

function ConfigManager:Unregister(flag: string)
    self._components[flag] = nil
end

function ConfigManager:Snapshot(): {[string]: any}
    local data = { _version = SchemaVersion, values = {} }
    for flag, h in pairs(self._components) do
        local ok, val = pcall(h.Get)
        if ok then data.values[flag] = val end
    end
    return data
end

function ConfigManager:Apply(data: {[string]: any})
    if type(data) ~= "table" then return false, "invalid data" end
    local values = data.values or data
    if type(values) ~= "table" then return false, "invalid values" end
    for flag, val in pairs(values) do
        local h = self._components[flag]
        local okType = true
        if h and h.Get then
            local cur = h.Get()
            if cur ~= nil and val ~= nil and type(cur) ~= type(val) then okType = false end
        end
        if not okType then
            warn("[Omega] Skipped config value with the wrong type for flag " .. tostring(flag))
        elseif h and h.Set then
            -- silent=true: update visuals/state without firing user callbacks
            local ok, err = pcall(h.Set, val, true)
            if not ok then warn("[Omega] Config apply failed for " .. flag .. ": " .. tostring(err)) end
        end
    end
    for _, fn in ipairs(self._onLoaded) do pcall(fn, values) end
    return true
end

function ConfigManager:ResetAll()
    for _, h in pairs(self._components) do
        local ok, err = pcall(function()
            if h.Reset then h.Reset() else h.Set(h.Default, true) end
        end)
        if not ok then warn("[Omega] Config reset failed: " .. tostring(err)) end
    end
end

function ConfigManager:Save(name: string): (boolean, string?)
    if not name or name == "" then return false, "name required" end
    local snap = self:Snapshot()
    local ok, encoded = pcall(HttpService.JSONEncode, HttpService, snap)
    if not ok then return false, "encode failed" end
    local sok, serr = pcall(self._adapter.Save, self._adapter, name, encoded)
    if not sok then return false, tostring(serr) end
    self._currentName = name
    return true
end

function ConfigManager:Load(name: string): (boolean, string?)
    if not name or name == "" then return false, "name required" end
    local ok, data = pcall(self._adapter.Load, self._adapter, name)
    if not ok or not data then return false, "not found" end
    if type(data) == "string" then
        local dok, decoded = pcall(HttpService.JSONDecode, HttpService, data)
        if not dok then return false, "decode failed" end
        data = decoded
    end
    self:Apply(data)
    self._currentName = name
    return true
end

function ConfigManager:Delete(name: string): boolean
    local ok = pcall(self._adapter.Delete, self._adapter, name)
    if self._currentName == name then self._currentName = nil end
    return ok
end

function ConfigManager:Rename(oldName: string, newName: string): boolean
    if not self._adapter.Rename then
        -- Fallback: load, save under new name, delete old.
        local ok = self:Load(oldName)
        if not ok then return false end
        if not self:Save(newName) then return false end
        return self:Delete(oldName)
    end
    local ok = pcall(self._adapter.Rename, self._adapter, oldName, newName)
    if ok and self._currentName == oldName then self._currentName = newName end
    return ok
end

-- Names starting with "__" are reserved for Omega's own storage (custom
-- themes, preferences) and are hidden from the list.
function ConfigManager:List(): {string}
    local ok, names = pcall(self._adapter.List, self._adapter)
    if not ok or type(names) ~= "table" then return {} end
    local out = {}
    for _, n in ipairs(names) do
        if type(n) == "string" and n:sub(1, 2) ~= "__" then table.insert(out, n) end
    end
    return out
end

-- Raw JSON storage through the adapter, used for themes and preferences.
function ConfigManager:SaveRaw(name: string, data: any): boolean
    local ok, encoded = pcall(HttpService.JSONEncode, HttpService, data)
    if not ok then return false end
    local sok = pcall(self._adapter.Save, self._adapter, name, encoded)
    return sok
end

function ConfigManager:LoadRaw(name: string): any
    local ok, data = pcall(self._adapter.Load, self._adapter, name)
    if not ok or data == nil then return nil end
    if type(data) == "string" then
        local dok, decoded = pcall(HttpService.JSONDecode, HttpService, data)
        return dok and decoded or nil
    end
    return data
end

function ConfigManager:Current(): string?
    return self._currentName
end

function ConfigManager:Export(): string
    local snap = self:Snapshot()
    return HttpService:JSONEncode(snap)
end

function ConfigManager:Import(encoded: string): (boolean, string?)
    local ok, decoded = pcall(HttpService.JSONDecode, HttpService, encoded)
    if not ok then return false, "decode failed" end
    self:Apply(decoded)
    return true
end

function ConfigManager:OnLoaded(fn)
    table.insert(self._onLoaded, fn)
end

function ConfigManager:SetDefault(name: string)
    self._defaultName = name
end

function ConfigManager:GetDefault(): string?
    return self._defaultName
end

function ConfigManager:LoadDefault(): boolean
    if self._defaultName then
        local ok = self:Load(self._defaultName)
        return ok == true
    end
    return false
end

Omega._ConfigManager = ConfigManager
Omega._MemoryAdapter = makeMemoryAdapter

-- ============================================================================
-- SECTION 9: PLAYER AND STATISTICS PROVIDERS
-- ============================================================================

local PlayerInfo = {}
PlayerInfo.__index = PlayerInfo

function PlayerInfo.new()
    local self = setmetatable({
        _gameName   = nil,
        _joinedAt   = tick(),
    }, PlayerInfo)
    task.spawn(function()
        local ok, info = pcall(function()
            return MarketplaceService:GetProductInfo(game.PlaceId)
        end)
        if ok and info and info.Name then
            self._gameName = info.Name
        end
    end)
    return self
end

function PlayerInfo:GetThumbnail(userId: number?, size: number?): string
    return Prim.headshot(userId or LocalPlayer.UserId, size or 150)
end

function PlayerInfo:GetDisplayName(): string
    return LocalPlayer.DisplayName
end

function PlayerInfo:GetUserName(): string
    return LocalPlayer.Name
end

function PlayerInfo:GetAccountAge(): number
    return LocalPlayer.AccountAge or 0
end

-- "4y 11m old", "3m old", "12d old"
function PlayerInfo:GetAccountAgeText(): string
    local days = self:GetAccountAge()
    local years = math.floor(days / 365)
    local months = math.floor((days % 365) / 30)
    if years > 0 then return string.format("%dy %dm old", years, months) end
    if months > 0 then return string.format("%dm old", months) end
    return string.format("%dd old", days)
end

function PlayerInfo:GetGameName(fallback: string?): string
    return self._gameName or fallback or "Unknown Game"
end

function PlayerInfo:GetPlaceId(): number
    return game.PlaceId
end

function PlayerInfo:GetSessionDuration(): number
    return tick() - self._joinedAt
end

Omega._PlayerInfo = PlayerInfo

-- ----- Live statistics -----

local StatsProvider = {}
StatsProvider.__index = StatsProvider

function StatsProvider.new()
    local self = setmetatable({
        _fps = 0,
        _fpsSamples = {},
        _lastFrame = tick(),
        _history = { fps = {}, ping = {} },
        _maxHistory = 60,
        _listeners = {},
        _running = true,
    }, StatsProvider)

    self._renderConn = RunService.RenderStepped:Connect(function()
        local now = tick()
        local dt = now - self._lastFrame
        self._lastFrame = now
        if dt > 0 then
            local fps = 1 / dt
            table.insert(self._fpsSamples, fps)
            if #self._fpsSamples > 20 then table.remove(self._fpsSamples, 1) end
        end
    end)

    self._tickThread = task.spawn(function()
        while self._running do
            -- compute averaged fps
            local sum = 0
            for _, v in ipairs(self._fpsSamples) do sum += v end
            local avg = (#self._fpsSamples > 0) and (sum / #self._fpsSamples) or 0
            self._fps = avg
            self:_pushHistory("fps", avg)
            self:_pushHistory("ping", self:GetPing())
            for _, fn in ipairs(self._listeners) do
                pcall(fn, self)
            end
            task.wait(0.5)
        end
    end)
    return self
end

function StatsProvider:_pushHistory(key: string, val: number)
    local h = self._history[key]
    table.insert(h, val)
    if #h > self._maxHistory then table.remove(h, 1) end
end

function StatsProvider:GetHistory(key: string): {number}
    return self._history[key] or {}
end

function StatsProvider:GetFPS(): number
    return self._fps
end

function StatsProvider:GetPing(): number?
    -- Only available on live servers.
    local ok, ping = pcall(function()
        local st = Stats:FindFirstChild("Network")
        if st then
            local serverStats = st:FindFirstChild("ServerStatsItem")
            if serverStats then
                local item = serverStats:FindFirstChild("Data Ping")
                if item then return item:GetValue() end
            end
        end
        return LocalPlayer:GetNetworkPing() * 1000
    end)
    if ok and type(ping) == "number" and ping > 0 then return ping end
    return nil
end

function StatsProvider:GetMemory(): number?
    local ok, mb = pcall(function()
        return Stats:GetTotalMemoryUsageMb()
    end)
    if ok and type(mb) == "number" then return mb end
    return nil
end

function StatsProvider:GetPlayerCount(): number
    return #Players:GetPlayers()
end

function StatsProvider:GetMaxPlayers(): number
    return Players.MaxPlayers
end

function StatsProvider:OnTick(fn)
    table.insert(self._listeners, fn)
end

function StatsProvider:Destroy()
    self._running = false
    if self._renderConn then self._renderConn:Disconnect() end
end

Omega._StatsProvider = StatsProvider

-- ============================================================================
-- SECTION 10: COMPONENT BASE
-- ============================================================================
-- Common helpers every component uses: theme wiring, flag registration,
-- tooltip, disabled/visible state, universal :Set/:Get/:Destroy methods.

local function makeThemeable(container: {[string]: any}, theme: any, apply: (any) -> ())
    -- Apply once, then subscribe for changes.
    local ok, err = pcall(apply, theme:GetCurrent())
    if not ok then warn("[Omega] Theme apply failed: " .. tostring(err)) end
    local disconnect = theme:OnChanged(function(t) pcall(apply, t) end)
    container._themeDisconnect = disconnect
end

-- Shared behaviour mixed into every component object. Components may override
-- Set/Get/Reset; the rest is universal.
local function attachBase(self: {[string]: any}, opts: {[string]: any})
    self._opts        = opts
    self._disabled    = opts.Disabled == true
    self._visible     = opts.Visible ~= false
    self._tooltip     = opts.Tooltip
    self._destroyed   = false
    self._janitor     = Janitor.new()

    function self:SetVisible(v: boolean)
        self._visible = v
        if self._root then self._root.Visible = v end
    end
    function self:SetDisabled(v: boolean)
        self._disabled = v
        if self._applyDisabled then self._applyDisabled(v) end
    end
    function self:SetTooltip(text: string?)
        self._tooltip = text
    end
    function self:SetName(name: string)
        if self._labelInst then self._labelInst.Text = name end
        self._opts.Name = name
        if self._window and self._window._search then
            self._window._search:Refresh()
        end
    end
    function self:SetDescription(desc: string?)
        if self._descInst then
            self._descInst.Text = desc or ""
            self._descInst.Visible = desc ~= nil and desc ~= ""
        end
        self._opts.Description = desc
        if self._window and self._window._search then
            self._window._search:Refresh()
        end
    end
    function self:SetCallback(fn)
        self._opts.Callback = fn
    end
    function self:Destroy()
        if self._destroyed then return end
        self._destroyed = true
        if self._themeDisconnect then pcall(self._themeDisconnect) end
        if self._window and self._opts.Flag then
            self._window._config:Unregister(self._opts.Flag)
        end
        if self._janitor then self._janitor:Destroy() end
        if self._root then self._root:Destroy() end
        if self._parentSection then
            self._parentSection:_removeComponent(self)
        end
    end
end

-- ============================================================================
-- SECTION 11: COMPONENT CARD + BUTTONS
-- ============================================================================

local Components = {}

local FONT_BOLD   = Enum.Font.GothamBold
local FONT_MEDIUM = Enum.Font.GothamMedium
local FONT_BODY   = Enum.Font.Gotham

-- Builds the standard Omega card every row component sits on: a soft vertical
-- gradient surface, a hairline border that brightens on hover, an optional
-- accent icon tile, a bold title and a muted description.
--
-- spec.Height      total height (defaults to 40, or 50 with a description)
-- spec.Header      height of the title band when the card holds more below it
-- spec.Right       UDim width of the right-hand control area
-- spec.Clickable   hover/press feedback on the whole card
local function makeRow(self, section, opts, spec)
    spec = spec or {}
    local window = section._window
    local theme  = window._theme
    local hasDesc = type(opts.Description) == "string" and opts.Description ~= ""
    local height = spec.Height or (hasDesc and 50 or 40)
    local band = spec.Header or height
    local right = spec.Right or UDim.new(0, 0)

    local root = Util.new("TextButton", {
        Name = (self._type or "Row") .. "_" .. tostring(opts.Name or ""),
        Size = UDim2.new(1, 0, 0, height),
        BackgroundColor3 = Color3.new(1, 1, 1),
        AutoButtonColor = false, Text = "", ClipsDescendants = false,
        LayoutOrder = opts.LayoutOrder or 0,
        Visible = self._visible,
    })
    Prim.corner(root, 7)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)

    -- Hover wash: a white layer faded almost to nothing.
    local wash = Util.new("Frame", {
        Name = "Wash", Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
        BackgroundTransparency = 1, BorderSizePixel = 0, ZIndex = 0, Parent = root,
    })
    Prim.corner(wash, 7)

    local x = 12
    local tile, tileIcon, tileStroke
    local iconId = resolveIcon(opts.Icon)
    if iconId then
        tile, tileIcon, tileStroke = Prim.tile(iconId, 28, root)
        tile.AnchorPoint = Vector2.new(0, 0.5)
        tile.Position = UDim2.new(0, 10, 0, band / 2)
        x = 48
    end

    local textBox = Util.new("Frame", {
        Name = "Text", BackgroundTransparency = 1,
        Position = UDim2.fromOffset(x, 0),
        Size = UDim2.new(1 - right.Scale, -(x + right.Offset + 18), 0, band),
        Parent = root,
    })
    local title = Prim.label(opts.Name or "", 13, FONT_BOLD)
    title.Name = "Title"
    title.Parent = textBox
    local desc
    if hasDesc then
        title.Position = UDim2.new(0, 0, 0.5, -15)
        title.Size = UDim2.new(1, 0, 0, 16)
        desc = Prim.label(opts.Description, 11, FONT_BODY)
        desc.Name = "Description"
        desc.Position = UDim2.new(0, 0, 0.5, 2)
        desc.Size = UDim2.new(1, 0, 0, 14)
        desc.Parent = textBox
    else
        title.Size = UDim2.fromScale(1, 1)
    end

    local rightBox = Util.new("Frame", {
        Name = "Right", BackgroundTransparency = 1,
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -12, 0, band / 2),
        Size = UDim2.new(right.Scale, right.Offset, 0, math.min(band - 12, 28)),
        Parent = root,
    })

    local row = {
        Root = root, Stroke = stroke, Gradient = grad, Wash = wash, Title = title, Desc = desc,
        Right = rightBox, Tile = tile, TileIcon = tileIcon, TileStroke = tileStroke, Band = band,
        Hovered = false, Extra = nil,
    }

    function row.Paint(t)
        Prim.setGradient(grad, t.CardTop, t.Component)
        stroke.Color = row.Hovered and t.BorderLight or t.Border
        title.TextColor3 = t.Text
        if desc then desc.TextColor3 = t.TextMuted end
        if tile then
            tile.BackgroundColor3 = t.AccentMuted
            tileStroke.Color = t.Accent
            tileIcon.ImageColor3 = t.AccentHover
        end
        if row.Extra then row.Extra(t) end
    end

    self._janitor:Add(root.MouseEnter:Connect(function()
        if self._disabled then return end
        row.Hovered = true
        Anim.tween(stroke, { Color = theme:GetCurrent().BorderLight }, 0.12)
        Anim.tween(wash, { BackgroundTransparency = 0.975 }, 0.12)
    end))
    self._janitor:Add(root.MouseLeave:Connect(function()
        row.Hovered = false
        Anim.tween(stroke, { Color = theme:GetCurrent().Border }, 0.15)
        Anim.tween(wash, { BackgroundTransparency = 1 }, 0.15)
    end))
    if spec.Clickable then
        self._janitor:Add(root.MouseButton1Down:Connect(function()
            if self._disabled then return end
            Anim.tween(wash, { BackgroundTransparency = 0.95 }, 0.06)
        end))
        self._janitor:Add(root.MouseButton1Up:Connect(function()
            Anim.tween(wash, { BackgroundTransparency = row.Hovered and 0.975 or 1 }, 0.12)
        end))
    end

    self._labelInst = title
    self._descInst = desc
    self._root = root
    return row
end

-- Rows built without a description get one later through SetDescription; the
-- base implementation only edits an existing label, which is all we need.
local function bindRowTheme(self, row)
    makeThemeable(self, self._window._theme, row.Paint)
end

-- Infinite spin used for loading states (one tween, no per-frame connection).
local function spin(image: ImageLabel): Tween
    image.Rotation = 0
    local tw = TweenService:Create(image, TweenInfo.new(0.9, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1), { Rotation = 360 })
    tw:Play()
    return tw
end

Omega._MakeRow = makeRow

-- ----- Button -----

function Components.Button(section, opts)
    opts = opts or {}
    opts.Name = opts.Name or "Button"
    local variant = string.lower(opts.Variant or "standard")
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = "Button" }, {})
    attachBase(self, opts)

    local row = makeRow(self, section, opts, { Right = UDim.new(0, 18), Clickable = true })
    local root = row.Root

    local chevron = Prim.image(resolveIcon("chevron-right"), UDim2.fromOffset(16, 16))
    chevron.AnchorPoint = Vector2.new(1, 0.5)
    chevron.Position = UDim2.fromScale(1, 0.5)
    chevron.Parent = row.Right

    local spinner = Prim.image(resolveIcon("loader"), UDim2.fromOffset(16, 16))
    spinner.AnchorPoint = Vector2.new(1, 0.5)
    spinner.Position = UDim2.fromScale(1, 0.5)
    spinner.Visible = false
    spinner.Parent = row.Right
    local spinTween

    row.Extra = function(t)
        if variant == "accent" then
            Prim.setGradient(row.Gradient, t.AccentDark, t.Accent)
            row.Gradient.Rotation = 0
            row.Stroke.Color = t.AccentHover
            row.Stroke.Transparency = 0.5
            row.Title.TextColor3 = t.AccentText
            if row.Desc then row.Desc.TextColor3 = t.AccentText:Lerp(t.Accent, 0.35) end
            if row.Tile then
                row.Tile.BackgroundColor3 = Color3.new(1, 1, 1)
                row.Tile.BackgroundTransparency = 0.85
                row.TileStroke.Color = Color3.new(1, 1, 1)
                row.TileIcon.ImageColor3 = t.AccentText
            end
            chevron.ImageColor3 = t.AccentText
            spinner.ImageColor3 = t.AccentText
        elseif variant == "destructive" then
            row.Title.TextColor3 = t.Error:Lerp(t.Text, 0.25)
            row.Stroke.Color = t.Error:Lerp(t.Border, 0.55)
            if row.Tile then
                row.Tile.BackgroundColor3 = t.Component:Lerp(t.Error, 0.18)
                row.TileStroke.Color = t.Error
                row.TileIcon.ImageColor3 = t.Error
            end
            chevron.ImageColor3 = t.Error
            spinner.ImageColor3 = t.Error
        elseif variant == "ghost" then
            row.Gradient.Enabled = false
            root.BackgroundTransparency = 1
            row.Stroke.Transparency = 0.6
            chevron.ImageColor3 = t.TextMuted
            spinner.ImageColor3 = t.TextMuted
        else
            if variant == "secondary" then
                Prim.setGradient(row.Gradient, t.Component, t.Secondary)
            end
            chevron.ImageColor3 = t.TextMuted
            spinner.ImageColor3 = t.Accent
        end
    end
    bindRowTheme(self, row)

    local busy = false
    local loading = false
    local function run()
        if self._disabled or loading or busy then return end
        if opts.Debounce and opts.Debounce > 0 then
            busy = true
            task.delay(opts.Debounce, function() busy = false end)
        end
        local cb = opts.Callback
        if opts.Confirm then
            window._dialogs:Confirm({
                Title = opts.ConfirmTitle or opts.Name,
                Description = opts.ConfirmDescription or "Are you sure?",
                Confirm = opts.ConfirmText or "Confirm",
                Destructive = variant == "destructive",
                Icon = opts.Icon,
                OnConfirm = function() if cb then Util.safeCall(cb) end end,
            })
        elseif cb then
            Util.safeCall(cb)
        end
    end

    self._janitor:Add(root.MouseButton1Click:Connect(run))
    self._janitor:Add(root.MouseEnter:Connect(function()
        if not self._disabled then Anim.tween(chevron, { Position = UDim2.new(1, 3, 0.5, 0) }, 0.15) end
    end))
    self._janitor:Add(root.MouseLeave:Connect(function()
        Anim.tween(chevron, { Position = UDim2.fromScale(1, 0.5) }, 0.15)
    end))

    self._applyDisabled = function(d)
        row.Title.TextTransparency = d and 0.55 or 0
        if row.Desc then row.Desc.TextTransparency = d and 0.55 or 0 end
        if row.TileIcon then row.TileIcon.ImageTransparency = d and 0.55 or 0 end
        chevron.ImageTransparency = d and 0.6 or 0
    end
    self._applyDisabled(self._disabled)

    function self:SetLoading(v: boolean)
        loading = v == true
        chevron.Visible = not loading
        spinner.Visible = loading
        if spinTween then spinTween:Cancel(); spinTween = nil end
        if loading then spinTween = spin(spinner) end
    end
    self._janitor:Add(function() if spinTween then spinTween:Cancel() end end)
    function self:Click() run() end
    function self:Set() end
    function self:Get() return nil end
    function self:Reset() end

    section:_add(self, root)
    return self
end

-- ----- IconButton -----

function Components.IconButton(section, opts)
    opts = opts or {}
    local window = section._window
    local theme  = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "IconButton" }, {})
    attachBase(self, opts)

    local size = opts.Size or 32
    local root = Util.new("TextButton", {
        Size = UDim2.fromOffset(size, size), BackgroundColor3 = Color3.new(1, 1, 1),
        AutoButtonColor = false, Text = "", LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible,
    })
    Prim.corner(root, 7)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)
    local img = Prim.image(resolveIcon(opts.Icon) or "", UDim2.fromOffset(math.floor(size * 0.5), math.floor(size * 0.5)))
    img.AnchorPoint = Vector2.new(0.5, 0.5); img.Position = UDim2.fromScale(0.5, 0.5); img.Parent = root

    local hovered = false
    makeThemeable(self, theme, function(t)
        Prim.setGradient(grad, t.CardTop, t.Component)
        stroke.Color = hovered and t.Accent or t.Border
        img.ImageColor3 = hovered and t.AccentHover or t.TextSecondary
    end)
    self._janitor:Add(root.MouseEnter:Connect(function()
        if self._disabled then return end
        hovered = true
        local t = theme:GetCurrent()
        Anim.tween(stroke, { Color = t.Accent }, 0.12); Anim.tween(img, { ImageColor3 = t.AccentHover }, 0.12)
    end))
    self._janitor:Add(root.MouseLeave:Connect(function()
        hovered = false
        local t = theme:GetCurrent()
        Anim.tween(stroke, { Color = t.Border }, 0.15); Anim.tween(img, { ImageColor3 = t.TextSecondary }, 0.15)
    end))
    self._janitor:Add(root.MouseButton1Click:Connect(function()
        if not self._disabled and opts.Callback then Util.safeCall(opts.Callback) end
    end))
    self._applyDisabled = function(d) img.ImageTransparency = d and 0.6 or 0 end
    function self:SetIcon(i) img.Image = resolveIcon(i) or "" end
    function self:Set() end
    function self:Get() return nil end
    function self:Reset() end

    self._root = root
    section:_add(self, root)
    return self
end

Omega._Components = Components
-- ============================================================================
-- SECTION 12: COMPONENTS — Toggle / Checkbox
-- ============================================================================

local function makeToggle(section, opts, checkbox: boolean)
    opts = opts or {}
    opts.Name = opts.Name or (checkbox and "Checkbox" or "Toggle")
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = checkbox and "Checkbox" or "Toggle" }, {})
    attachBase(self, opts)

    local state = opts.Default == true
    local flag = opts.Flag or Util.uid("toggle")

    local row = makeRow(self, section, opts, { Right = UDim.new(0, checkbox and 20 or 40), Clickable = true })
    local root = row.Root

    local track, knob, trackStroke, trackGrad, check
    if checkbox then
        track = Util.new("Frame", {
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.fromScale(1, 0.5),
            Size = UDim2.fromOffset(20, 20), BackgroundColor3 = Color3.new(1, 1, 1), Parent = row.Right,
        })
        Prim.corner(track, 5)
        trackStroke = Prim.stroke(track, Color3.new(), 1)
        trackGrad = Prim.gradient(track, Color3.new(), Color3.new(), 0)
        check = Prim.image(resolveIcon("check"), UDim2.fromOffset(13, 13))
        check.AnchorPoint = Vector2.new(0.5, 0.5); check.Position = UDim2.fromScale(0.5, 0.5); check.Parent = track
    else
        track = Util.new("Frame", {
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.fromScale(1, 0.5),
            Size = UDim2.fromOffset(40, 22), BackgroundColor3 = Color3.new(1, 1, 1), Parent = row.Right,
        })
        Prim.corner(track, 11)
        trackStroke = Prim.stroke(track, Color3.new(), 1)
        trackGrad = Prim.gradient(track, Color3.new(), Color3.new(), 0)
        knob = Util.new("Frame", {
            AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0),
            Size = UDim2.fromOffset(16, 16), Parent = track,
        })
        Prim.corner(knob, 8)
    end

    local function paint(animate: boolean)
        local t = theme:GetCurrent()
        local dur = animate and 0.18 or 0
        if state then
            Prim.setGradient(trackGrad, t.AccentDark, t.Accent)
            Anim.tween(trackStroke, { Color = t.AccentHover, Transparency = 0.35 }, dur)
        else
            Prim.setGradient(trackGrad, t.Secondary, t.Secondary)
            Anim.tween(trackStroke, { Color = t.BorderLight, Transparency = 0 }, dur)
        end
        if knob then
            Anim.tween(knob, {
                Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0),
                BackgroundColor3 = state and t.AccentText or t.TextMuted,
            }, dur, Enum.EasingStyle.Back)
        end
        if check then
            check.ImageColor3 = t.AccentText
            Anim.tween(check, { ImageTransparency = state and 0 or 1 }, dur)
        end
    end

    row.Extra = function() paint(false) end
    bindRowTheme(self, row)

    local function setState(v: boolean, silent: boolean?)
        if v == state then return end
        state = v
        paint(true)
        if not silent and opts.Callback then Util.safeCall(opts.Callback, state) end
    end

    self._janitor:Add(root.MouseButton1Click:Connect(function()
        if self._disabled then return end
        setState(not state, false)
    end))

    self._applyDisabled = function(d)
        row.Title.TextTransparency = d and 0.55 or 0
        if row.Desc then row.Desc.TextTransparency = d and 0.55 or 0 end
        track.BackgroundTransparency = d and 0.5 or 0
    end
    self._applyDisabled(self._disabled)

    function self:Set(v, silent) setState(v == true, silent) end
    function self:Get() return state end
    function self:Reset() setState(opts.Default == true, false) end

    window._config:Register(flag, {
        Get = function() return state end,
        Set = function(v, silent) setState(v == true, silent) end,
        Default = opts.Default == true,
    })

    if opts.FireOnLoad and opts.Callback then
        task.defer(function() Util.safeCall(opts.Callback, state) end)
    end

    section:_add(self, root)
    return self
end

function Components.Toggle(section, opts) return makeToggle(section, opts, false) end
function Components.Checkbox(section, opts) return makeToggle(section, opts, true) end
-- ============================================================================
-- SECTION 13: COMPONENTS — Slider / Range Slider
-- ============================================================================

local function makeSlider(section, opts, isRange: boolean)
    opts = opts or {}
    opts.Name = opts.Name or (isRange and "Range" or "Slider")
    opts.Min = opts.Min or 0
    opts.Max = opts.Max or 100
    opts.Increment = opts.Increment or 1
    if opts.Max <= opts.Min then opts.Max = opts.Min + 1 end
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = isRange and "RangeSlider" or "Slider" }, {})
    attachBase(self, opts)
    local flag = opts.Flag or Util.uid("slider")

    local function snap(n: number): number
        local v = Util.clamp(n, opts.Min, opts.Max)
        v = opts.Min + Util.round(v - opts.Min, opts.Increment)
        v = Util.clamp(v, opts.Min, opts.Max)
        local p = opts.Precision
        if p then
            local m = 10 ^ p
            v = math.floor(v * m + 0.5) / m
        end
        return v
    end

    local value
    if isRange then
        local d = type(opts.Default) == "table" and opts.Default or { opts.Min, opts.Max }
        value = { snap(d[1] or opts.Min), snap(d[2] or opts.Max) }
    else
        value = snap(tonumber(opts.Default) or opts.Min)
    end

    local hasDesc = type(opts.Description) == "string" and opts.Description ~= ""
    local band = hasDesc and 46 or 34
    local row = makeRow(self, section, opts, { Height = band + 22, Header = band, Right = UDim.new(0, isRange and 104 or 58) })
    local root = row.Root

    local valueBox = Util.new("TextBox", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.fromScale(1, 0.5),
        Size = UDim2.new(1, 0, 0, 22), BackgroundColor3 = Color3.new(),
        Font = FONT_BOLD, TextSize = 12, Text = "", ClearTextOnFocus = false,
        TextEditable = not isRange, Parent = row.Right,
    })
    Prim.corner(valueBox, 5)
    local valueStroke = Prim.stroke(valueBox, Color3.new(), 1)

    local track = Util.new("Frame", {
        Position = UDim2.new(0, 12, 0, band + 4), Size = UDim2.new(1, -24, 0, 6),
        BackgroundColor3 = Color3.new(), Parent = root,
    })
    Prim.corner(track, 3)
    local trackStroke = Prim.stroke(track, Color3.new(), 1)
    local fill = Util.new("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = Color3.new(1, 1, 1), Parent = track })
    Prim.corner(fill, 3)
    local fillGrad = Prim.gradient(fill, Color3.new(), Color3.new(), 0)

    local function makeKnob()
        local k = Util.new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5),
            Size = UDim2.fromOffset(14, 14), ZIndex = 3, Parent = track,
        })
        Prim.corner(k, 7)
        local s = Prim.stroke(k, Color3.new(), 2)
        return k, s
    end
    local knobA, knobAStroke = makeKnob()
    local knobB, knobBStroke
    if isRange then knobB, knobBStroke = makeKnob() end

    local function fmt(v: number): string
        local s
        if opts.Precision and opts.Precision > 0 then
            s = string.format("%." .. opts.Precision .. "f", v)
        elseif v == math.floor(v) then
            s = tostring(math.floor(v))
        else
            s = string.format("%.2f", v)
        end
        return (opts.Prefix or "") .. s .. (opts.Suffix or "")
    end

    local function ratio(v: number): number
        return (v - opts.Min) / (opts.Max - opts.Min)
    end

    local function render(animate: boolean?)
        local dur = animate and 0.08 or 0
        if isRange then
            local a, b = ratio(value[1]), ratio(value[2])
            Anim.tween(fill, { Position = UDim2.fromScale(a, 0), Size = UDim2.fromScale(b - a, 1) }, dur)
            Anim.tween(knobA, { Position = UDim2.fromScale(a, 0.5) }, dur)
            Anim.tween(knobB, { Position = UDim2.fromScale(b, 0.5) }, dur)
            valueBox.Text = fmt(value[1]) .. " – " .. fmt(value[2])
        else
            local p = ratio(value)
            Anim.tween(fill, { Size = UDim2.fromScale(p, 1) }, dur)
            Anim.tween(knobA, { Position = UDim2.fromScale(p, 0.5) }, dur)
            if not valueBox:IsFocused() then valueBox.Text = fmt(value) end
        end
    end

    row.Extra = function(t)
        valueBox.BackgroundColor3 = t.Secondary
        valueBox.TextColor3 = t.AccentHover
        valueStroke.Color = t.Border
        track.BackgroundColor3 = t.Secondary
        trackStroke.Color = t.Border
        Prim.setGradient(fillGrad, t.AccentDark, t.Accent)
        knobA.BackgroundColor3 = t.Text; knobAStroke.Color = t.Accent
        if knobB then knobB.BackgroundColor3 = t.Text; knobBStroke.Color = t.Accent end
    end
    bindRowTheme(self, row)
    render(false)

    local function fire()
        if opts.Callback then
            Util.safeCall(opts.Callback, isRange and { value[1], value[2] } or value)
        end
    end

    local function setValue(v, silent: boolean?, animate: boolean?)
        local changed
        if isRange then
            if type(v) ~= "table" then return end
            local lo, hi = snap(tonumber(v[1]) or opts.Min), snap(tonumber(v[2]) or opts.Max)
            if lo > hi then lo, hi = hi, lo end
            changed = lo ~= value[1] or hi ~= value[2]
            value = { lo, hi }
        else
            local n = tonumber(v)
            if not n then return end
            n = snap(n)
            changed = n ~= value
            value = n
        end
        render(animate)
        if changed and not silent then fire() end
    end

    -- Dragging (mouse + touch).
    local dragging = false
    local handle = 1
    local function valueAt(x: number): number
        local p = (x - track.AbsolutePosition.X) / math.max(1, track.AbsoluteSize.X)
        return opts.Min + Util.clamp(p, 0, 1) * (opts.Max - opts.Min)
    end
    local function dragTo(x: number)
        local v = valueAt(x)
        if isRange then
            local nv = { value[1], value[2] }
            nv[handle] = v
            if handle == 1 and snap(v) > value[2] then nv[1] = value[2] end
            if handle == 2 and snap(v) < value[1] then nv[2] = value[1] end
            setValue(nv, opts.ReleaseOnly, false)
        else
            setValue(v, opts.ReleaseOnly, false)
        end
    end

    local hit = Util.new("TextButton", {
        BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
        Position = UDim2.new(0, 4, 0, band - 4), Size = UDim2.new(1, -8, 0, 24), ZIndex = 4, Parent = root,
    })
    self._janitor:Add(hit.InputBegan:Connect(function(input)
        if self._disabled then return end
        if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
        dragging = true
        if isRange then
            local v = valueAt(input.Position.X)
            handle = math.abs(v - value[1]) <= math.abs(v - value[2]) and 1 or 2
        end
        dragTo(input.Position.X)
        Anim.tween(knobA, { Size = UDim2.fromOffset(16, 16) }, 0.1)
        if knobB then Anim.tween(knobB, { Size = UDim2.fromOffset(16, 16) }, 0.1) end
    end))
    self._janitor:Add(UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragTo(input.Position.X)
        end
    end))
    self._janitor:Add(UserInputService.InputEnded:Connect(function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
            Anim.tween(knobA, { Size = UDim2.fromOffset(14, 14) }, 0.1)
            if knobB then Anim.tween(knobB, { Size = UDim2.fromOffset(14, 14) }, 0.1) end
            if opts.ReleaseOnly then fire() end
        end
    end))

    -- Typed value.
    if not isRange then
        self._janitor:Add(valueBox.Focused:Connect(function()
            valueStroke.Color = theme:GetCurrent().Accent
            valueBox.Text = tostring(value)
        end))
        self._janitor:Add(valueBox.FocusLost:Connect(function()
            valueStroke.Color = theme:GetCurrent().Border
            local n = tonumber((valueBox.Text:gsub("[^%d%.%-]", "")))
            if n then setValue(n, false, true) end
            render(false)
        end))
    end

    -- Keyboard nudging while hovered.
    local hovering = false
    self._janitor:Add(root.MouseEnter:Connect(function() hovering = true end))
    self._janitor:Add(root.MouseLeave:Connect(function() hovering = false end))
    self._janitor:Add(UserInputService.InputBegan:Connect(function(input)
        if not hovering or isRange or self._disabled or UserInputService:GetFocusedTextBox() then return end
        if input.KeyCode == Enum.KeyCode.Left then setValue(value - opts.Increment, false, true)
        elseif input.KeyCode == Enum.KeyCode.Right then setValue(value + opts.Increment, false, true) end
    end))

    self._applyDisabled = function(d)
        row.Title.TextTransparency = d and 0.55 or 0
        fill.BackgroundTransparency = d and 0.6 or 0
        valueBox.TextEditable = not d and not isRange
    end
    self._applyDisabled(self._disabled)

    function self:Set(v, silent) setValue(v, silent, true) end
    function self:Get() return isRange and { value[1], value[2] } or value end
    function self:Reset() setValue(opts.Default or (isRange and { opts.Min, opts.Max } or opts.Min), false, true) end
    function self:SetRange(mn: number?, mx: number?)
        opts.Min = mn or opts.Min
        opts.Max = mx or opts.Max
        if opts.Max <= opts.Min then opts.Max = opts.Min + 1 end
        setValue(isRange and value or value, true, false)
        render(false)
    end

    window._config:Register(flag, {
        Get = function() return self:Get() end,
        Set = function(v, silent) setValue(v, silent, false) end,
        Default = opts.Default,
    })

    section:_add(self, root)
    return self
end

function Components.Slider(section, opts) return makeSlider(section, opts, false) end
function Components.RangeSlider(section, opts) return makeSlider(section, opts, true) end
-- ============================================================================
-- SECTION 14: COMPONENTS — Dropdown (single / multi / searchable)
-- ============================================================================

local function optionText(v): string
    if type(v) == "table" then return tostring(v.Name or v.Text or v[1]) end
    return tostring(v)
end

local function optionIcon(v): string?
    if type(v) == "table" and v.Icon then return resolveIcon(v.Icon) end
    return nil
end

local function sameOption(a, b): boolean
    if a == b then return true end
    if type(a) == "table" and type(b) ~= "table" then return optionText(a) == tostring(b) end
    if type(b) == "table" and type(a) ~= "table" then return optionText(b) == tostring(a) end
    return false
end

function Components.Dropdown(section, opts)
    opts = opts or {}
    opts.Name = opts.Name or "Dropdown"
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = "Dropdown" }, {})
    attachBase(self, opts)

    local multi = opts.Multi == true
    local searchable = opts.Search == true or multi
    local flag = opts.Flag or Util.uid("dropdown")
    local list = table.clone(opts.Options or {})
    local selected: any = nil
    local picked: {any} = {}

    local function isPicked(o): boolean
        for _, p in ipairs(picked) do if sameOption(p, o) then return true end end
        return false
    end
    local function pickedInOrder(): {any}
        local out = {}
        for _, o in ipairs(list) do if isPicked(o) then table.insert(out, o) end end
        return out
    end

    if multi then
        if type(opts.Default) == "table" then for _, v in ipairs(opts.Default) do table.insert(picked, v) end end
    else
        selected = opts.Default
    end

    local row = makeRow(self, section, opts, { Right = UDim.new(0.46, 0), Clickable = true })
    local root = row.Root

    local box = Util.new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(), Parent = row.Right })
    Prim.corner(box, 6)
    local boxStroke = Prim.stroke(box, Color3.new(), 1)
    local valueLabel = Prim.label("", 12, FONT_MEDIUM)
    valueLabel.Position = UDim2.fromOffset(10, 0)
    valueLabel.Size = UDim2.new(1, -34, 1, 0)
    valueLabel.Parent = box
    local chevron = Prim.image(resolveIcon("chevron-down"), UDim2.fromOffset(14, 14))
    chevron.AnchorPoint = Vector2.new(1, 0.5); chevron.Position = UDim2.new(1, -8, 0.5, 0); chevron.Parent = box

    local function displayText(): (string, boolean)
        if multi then
            local p = pickedInOrder()
            if #p == 0 then return opts.Placeholder or "None", false end
            if #p <= 2 then
                local names = {}
                for _, o in ipairs(p) do table.insert(names, optionText(o)) end
                return table.concat(names, ", "), true
            end
            return #p .. " selected", true
        end
        if selected == nil then return opts.Placeholder or "Select…", false end
        return optionText(selected), true
    end

    local function renderValue()
        local t = theme:GetCurrent()
        local text, has = displayText()
        valueLabel.Text = text
        valueLabel.TextColor3 = has and t.Text or t.TextMuted
    end

    row.Extra = function(t)
        box.BackgroundColor3 = t.Secondary
        boxStroke.Color = t.Border
        chevron.ImageColor3 = t.TextMuted
        renderValue()
    end
    bindRowTheme(self, row)

    local function fire()
        if not opts.Callback then return end
        if multi then Util.safeCall(opts.Callback, pickedInOrder()) else Util.safeCall(opts.Callback, selected) end
    end

    -- Popup ----------------------------------------------------------------
    local popup, optionsFrame, searchBox, dismissConn
    local isOpen = false

    local function close()
        if not isOpen then return end
        isOpen = false
        if dismissConn then dismissConn:Disconnect(); dismissConn = nil end
        Anim.tween(chevron, { Rotation = 0 }, 0.15)
        Anim.tween(boxStroke, { Color = theme:GetCurrent().Border }, 0.15)
        if popup then popup:Destroy(); popup = nil; optionsFrame = nil; searchBox = nil end
    end

    local function rebuild()
        if not optionsFrame then return end
        for _, c in ipairs(optionsFrame:GetChildren()) do
            if not c:IsA("UIListLayout") and not c:IsA("UIPadding") then c:Destroy() end
        end
        local t = theme:GetCurrent()
        local query = searchBox and searchBox.Text:lower() or ""
        local shown = 0
        for _, opt in ipairs(list) do
            local text = optionText(opt)
            if query == "" or text:lower():find(query, 1, true) then
                shown += 1
                local on = multi and isPicked(opt) or (not multi and selected ~= nil and sameOption(selected, opt))
                local item = Util.new("TextButton", {
                    Size = UDim2.new(1, 0, 0, 28), AutoButtonColor = false, Text = "",
                    BackgroundColor3 = on and t.AccentMuted or t.Elevated,
                    BackgroundTransparency = on and 0 or 1, LayoutOrder = shown, ZIndex = 202, Parent = optionsFrame,
                })
                Prim.corner(item, 5)
                local bar = Util.new("Frame", {
                    Size = UDim2.fromOffset(3, 14), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, 0),
                    BackgroundColor3 = t.Accent, BackgroundTransparency = on and 0 or 1, ZIndex = 203, Parent = item,
                })
                Prim.corner(bar, 2)
                local tx = 10
                local ic = optionIcon(opt)
                if ic then
                    local img = Prim.image(ic, UDim2.fromOffset(14, 14))
                    img.AnchorPoint = Vector2.new(0, 0.5); img.Position = UDim2.new(0, 10, 0.5, 0)
                    img.ImageColor3 = on and t.AccentHover or t.TextSecondary; img.ZIndex = 203; img.Parent = item
                    tx = 30
                end
                local lab = Prim.label(text, 12, on and FONT_BOLD or FONT_MEDIUM)
                lab.Position = UDim2.fromOffset(tx, 0); lab.Size = UDim2.new(1, -(tx + 28), 1, 0)
                lab.TextColor3 = on and t.Text or t.TextSecondary; lab.ZIndex = 203; lab.Parent = item
                if on then
                    local tick = Prim.image(resolveIcon("check"), UDim2.fromOffset(14, 14))
                    tick.AnchorPoint = Vector2.new(1, 0.5); tick.Position = UDim2.new(1, -8, 0.5, 0)
                    tick.ImageColor3 = t.AccentHover; tick.ZIndex = 203; tick.Parent = item
                end
                item.MouseEnter:Connect(function()
                    if not on then Anim.tween(item, { BackgroundTransparency = 0, BackgroundColor3 = t.Hover }, 0.08) end
                end)
                item.MouseLeave:Connect(function()
                    if not on then Anim.tween(item, { BackgroundTransparency = 1 }, 0.1) end
                end)
                item.MouseButton1Click:Connect(function()
                    if multi then
                        if isPicked(opt) then
                            for i = #picked, 1, -1 do if sameOption(picked[i], opt) then table.remove(picked, i) end end
                        else
                            table.insert(picked, opt)
                        end
                        renderValue(); rebuild(); fire()
                    else
                        selected = opt
                        renderValue(); close(); fire()
                    end
                end)
            end
        end
        if shown == 0 then
            local empty = Prim.label(#list == 0 and "No options available" or "No matches", 12, FONT_MEDIUM)
            empty.TextXAlignment = Enum.TextXAlignment.Center
            empty.Size = UDim2.new(1, 0, 0, 32); empty.TextColor3 = t.TextMuted; empty.ZIndex = 203
            empty.Parent = optionsFrame
        end
    end

    local function open()
        if isOpen then close(); return end
        isOpen = true
        local t = theme:GetCurrent()
        local layer = window._overlay
        Anim.tween(chevron, { Rotation = 180 }, 0.15)
        Anim.tween(boxStroke, { Color = t.Accent }, 0.15)

        local visible = math.max(1, math.min(opts.MaxVisible or 7, #list))
        local headerH = (searchable and 34 or 0) + (multi and 28 or 0)
        local h = 12 + headerH + visible * 30
        local w = math.max(box.AbsoluteSize.X, 190)

        local bp, bs, lp, ls = box.AbsolutePosition, box.AbsoluteSize, layer.AbsolutePosition, layer.AbsoluteSize
        local x = math.clamp(bp.X + bs.X - w - lp.X, 4, math.max(4, ls.X - w - 4))
        local below = bp.Y + bs.Y + 6 - lp.Y
        local y = below
        if below + h > ls.Y - 4 then
            local above = bp.Y - 6 - h - lp.Y
            y = above >= 4 and above or math.max(4, ls.Y - h - 4)
        end

        popup = Util.new("Frame", {
            Name = "DropdownPopup", Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(w, h),
            BackgroundColor3 = t.Elevated, ZIndex = 200, Parent = layer,
        })
        Prim.corner(popup, 8)
        local ps = Prim.stroke(popup, t.Accent, 1); ps.Transparency = 0.45
        Prim.padding(popup, 6)

        local yOff = 0
        if searchable then
            searchBox = Util.new("TextBox", {
                Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = t.Secondary,
                Font = FONT_MEDIUM, TextSize = 12, Text = "", PlaceholderText = "Search…",
                TextColor3 = t.Text, PlaceholderColor3 = t.TextMuted, TextXAlignment = Enum.TextXAlignment.Left,
                ClearTextOnFocus = false, ZIndex = 201, Parent = popup,
            })
            Prim.corner(searchBox, 5); Prim.stroke(searchBox, t.Border, 1); Prim.padding(searchBox, 0, 8, 0, 28)
            local si = Prim.image(resolveIcon("search"), UDim2.fromOffset(13, 13))
            si.AnchorPoint = Vector2.new(0, 0.5); si.Position = UDim2.new(0, -20, 0.5, 0); si.ImageColor3 = t.TextMuted; si.ZIndex = 202; si.Parent = searchBox
            searchBox:GetPropertyChangedSignal("Text"):Connect(rebuild)
            yOff = 34
        end
        if multi then
            local bar = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(0, yOff), Size = UDim2.new(1, 0, 0, 22), ZIndex = 201, Parent = popup })
            Prim.listLayout(bar, 6, true)
            local function mini(text, cb)
                local b = Util.new("TextButton", {
                    Size = UDim2.new(0.5, -3, 1, 0), BackgroundColor3 = t.Secondary, AutoButtonColor = false,
                    Font = FONT_BOLD, TextSize = 11, Text = text, TextColor3 = t.TextSecondary, ZIndex = 202, Parent = bar,
                })
                Prim.corner(b, 5); Prim.stroke(b, t.Border, 1)
                b.MouseButton1Click:Connect(cb)
            end
            mini("Select all", function() picked = table.clone(list); renderValue(); rebuild(); fire() end)
            mini("Clear", function() table.clear(picked); renderValue(); rebuild(); fire() end)
            yOff += 28
        end

        optionsFrame = Prim.scroller()
        optionsFrame.Position = UDim2.fromOffset(0, yOff)
        optionsFrame.Size = UDim2.new(1, 0, 1, -yOff)
        optionsFrame.ScrollBarImageColor3 = t.Scrollbar
        optionsFrame.ZIndex = 201
        optionsFrame.Parent = popup
        Prim.listLayout(optionsFrame, 2)
        rebuild()

        popup.Size = UDim2.fromOffset(w, h - 6)
        Anim.tween(popup, { Size = UDim2.fromOffset(w, h) }, 0.12)

        dismissConn = UserInputService.InputBegan:Connect(function(input)
            if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then return end
            if not popup then return end
            local m = input.Position
            local function inside(g: GuiObject)
                local p, s = g.AbsolutePosition, g.AbsoluteSize
                return m.X >= p.X and m.X <= p.X + s.X and m.Y >= p.Y and m.Y <= p.Y + s.Y
            end
            if not inside(popup) and not inside(box) then close() end
        end)
    end

    self._janitor:Add(root.MouseButton1Click:Connect(function()
        if self._disabled then return end
        open()
    end))
    self._janitor:Add(close)

    self._applyDisabled = function(d)
        row.Title.TextTransparency = d and 0.55 or 0
        valueLabel.TextTransparency = d and 0.5 or 0
        if d then close() end
    end
    self._applyDisabled(self._disabled)

    function self:Set(v, silent)
        if multi then
            picked = {}
            if type(v) == "table" then for _, o in ipairs(v) do table.insert(picked, o) end end
        else
            selected = v
        end
        renderValue(); rebuild()
        if not silent then fire() end
    end
    function self:Get() if multi then return pickedInOrder() end return selected end
    function self:Reset() self:Set(multi and (opts.Default or {}) or opts.Default, false) end
    function self:SetOptions(newList)
        list = table.clone(newList or {})
        if multi then
            for i = #picked, 1, -1 do
                local keep = false
                for _, o in ipairs(list) do if sameOption(o, picked[i]) then keep = true; break end end
                if not keep then table.remove(picked, i) end
            end
        elseif selected ~= nil then
            local keep = false
            for _, o in ipairs(list) do if sameOption(o, selected) then keep = true; break end end
            if not keep then selected = nil end
        end
        renderValue(); rebuild()
    end
    function self:AddOption(o) table.insert(list, o); rebuild() end
    function self:RemoveOption(o)
        for i = #list, 1, -1 do if sameOption(list[i], o) then table.remove(list, i) end end
        self:SetOptions(list)
    end
    function self:Clear() if multi then table.clear(picked) else selected = nil end; renderValue(); rebuild() end
    function self:Open() if not isOpen then open() end end
    function self:Close() close() end

    window._config:Register(flag, {
        Get = function() return self:Get() end,
        Set = function(v, silent) self:Set(v, silent) end,
        Default = opts.Default,
    })

    section:_add(self, root)
    return self
end

function Components.MultiDropdown(section, opts) opts = opts or {}; opts.Multi = true; return Components.Dropdown(section, opts) end
function Components.SearchableDropdown(section, opts) opts = opts or {}; opts.Search = true; return Components.Dropdown(section, opts) end
-- ============================================================================
-- SECTION 15: COMPONENTS — Inputs, Keybind, Label, Paragraph, Divider, Spacer
-- ============================================================================

local function makeInput(section, opts, numeric: boolean, multiline: boolean)
    opts = opts or {}
    opts.Name = opts.Name or (numeric and "Number" or "Input")
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section,
        _type = multiline and "MultilineInput" or (numeric and "NumberInput" or "TextInput") }, {})
    attachBase(self, opts)
    local flag = opts.Flag or Util.uid("input")

    local value: any
    if numeric then value = tonumber(opts.Default) or 0 else value = tostring(opts.Default or "") end

    local row, box
    local hasDesc = type(opts.Description) == "string" and opts.Description ~= ""
    if multiline then
        local band = hasDesc and 46 or 34
        row = makeRow(self, section, opts, { Height = band + 74, Header = band })
        box = Util.new("TextBox", {
            Position = UDim2.new(0, 12, 0, band), Size = UDim2.new(1, -24, 0, 64),
            MultiLine = true, TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top,
            Parent = row.Root,
        })
        Prim.padding(box, 8, 10, 8, 10)
    else
        row = makeRow(self, section, opts, { Right = numeric and UDim.new(0, 96) or UDim.new(0.46, 0) })
        box = Util.new("TextBox", { Size = UDim2.fromScale(1, 1), Parent = row.Right })
        Prim.padding(box, 0, 10, 0, 10)
        box.TextXAlignment = numeric and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left
    end
    box.Font = FONT_MEDIUM
    box.TextSize = 12
    box.Text = tostring(value)
    box.PlaceholderText = opts.Placeholder or (numeric and "0" or "Type here…")
    box.ClearTextOnFocus = false
    box.TextTruncate = multiline and Enum.TextTruncate.None or Enum.TextTruncate.AtEnd
    if not multiline then box.TextXAlignment = numeric and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left end
    Prim.corner(box, 6)
    local boxStroke = Prim.stroke(box, Color3.new(), 1)

    row.Extra = function(t)
        box.BackgroundColor3 = t.Secondary
        box.TextColor3 = t.Text
        box.PlaceholderColor3 = t.TextMuted
        boxStroke.Color = box:IsFocused() and t.Accent or t.Border
    end
    bindRowTheme(self, row)

    local function commit(silent: boolean?)
        local nv
        if numeric then
            nv = tonumber(box.Text) or value
            if opts.Min then nv = math.max(nv, opts.Min) end
            if opts.Max then nv = math.min(nv, opts.Max) end
            box.Text = tostring(nv)
        else
            nv = box.Text
            if opts.MaxLength and #nv > opts.MaxLength then nv = nv:sub(1, opts.MaxLength); box.Text = nv end
        end
        local changed = nv ~= value
        value = nv
        if changed and not silent and opts.Callback then Util.safeCall(opts.Callback, value) end
    end

    self._janitor:Add(box.Focused:Connect(function()
        Anim.tween(boxStroke, { Color = theme:GetCurrent().Accent }, 0.12)
    end))
    self._janitor:Add(box.FocusLost:Connect(function(enter)
        Anim.tween(boxStroke, { Color = theme:GetCurrent().Border }, 0.15)
        commit(false)
        if enter and opts.OnEnter then Util.safeCall(opts.OnEnter, value) end
    end))
    if opts.LiveUpdate then
        self._janitor:Add(box:GetPropertyChangedSignal("Text"):Connect(function()
            if box:IsFocused() then commit(false) end
        end))
    end
    self._janitor:Add(row.Root.MouseButton1Click:Connect(function()
        if not self._disabled then box:CaptureFocus() end
    end))

    self._applyDisabled = function(d)
        box.TextEditable = not d
        box.TextTransparency = d and 0.5 or 0
        row.Title.TextTransparency = d and 0.55 or 0
    end
    self._applyDisabled(self._disabled)

    function self:Set(v, silent)
        if numeric then value = tonumber(v) or 0 else value = tostring(v or "") end
        box.Text = tostring(value)
        if not silent and opts.Callback then Util.safeCall(opts.Callback, value) end
    end
    function self:Get() return value end
    function self:Reset() self:Set(opts.Default or (numeric and 0 or ""), false) end
    function self:Focus() box:CaptureFocus() end
    function self:SetPlaceholder(p) box.PlaceholderText = tostring(p or "") end

    window._config:Register(flag, {
        Get = function() return value end,
        Set = function(v, silent) self:Set(v, silent) end,
        Default = opts.Default,
    })

    section:_add(self, row.Root)
    return self
end

function Components.TextInput(section, opts) return makeInput(section, opts, false, false) end
function Components.MultilineInput(section, opts) return makeInput(section, opts, false, true) end
function Components.NumberInput(section, opts) return makeInput(section, opts, true, false) end

-- ----- Keybind -----

local function keyFromValue(v): Enum.KeyCode?
    if typeof(v) == "EnumItem" then return v :: any end
    if type(v) == "string" then
        local ok, k = pcall(function() return (Enum.KeyCode :: any)[v] end)
        if ok then return k end
    end
    return nil
end

local KEY_SHORT = {
    LeftShift = "LShift", RightShift = "RShift", LeftControl = "LCtrl", RightControl = "RCtrl",
    LeftAlt = "LAlt", RightAlt = "RAlt", Return = "Enter", Backquote = "`",
}

function Components.Keybind(section, opts)
    opts = opts or {}
    opts.Name = opts.Name or "Keybind"
    local mode = string.lower(opts.Mode or "press")
    local window = section._window
    local theme  = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = "Keybind" }, {})
    attachBase(self, opts)
    local flag = opts.Flag or Util.uid("keybind")
    local key: Enum.KeyCode? = keyFromValue(opts.Default)

    local row = makeRow(self, section, opts, { Right = UDim.new(0, 88), Clickable = true })
    local root = row.Root
    local pill = Util.new("Frame", { Size = UDim2.fromScale(1, 1), Parent = row.Right })
    Prim.corner(pill, 6)
    local pillStroke = Prim.stroke(pill, Color3.new(), 1)
    local keyLabel = Prim.label("", 12, FONT_BOLD)
    keyLabel.TextXAlignment = Enum.TextXAlignment.Center
    keyLabel.Size = UDim2.fromScale(1, 1)
    keyLabel.Parent = pill

    local listening = false
    local active = false

    local function render()
        local t = theme:GetCurrent()
        if listening then
            keyLabel.Text = "Press a key…"
            keyLabel.TextColor3 = t.TextSecondary
            pillStroke.Color = t.Accent
        else
            keyLabel.Text = key and (KEY_SHORT[key.Name] or key.Name) or "None"
            keyLabel.TextColor3 = key and t.AccentHover or t.TextMuted
            pillStroke.Color = (active and mode ~= "press") and t.Accent or t.Border
        end
        pill.BackgroundColor3 = t.Secondary
    end
    row.Extra = function() render() end
    bindRowTheme(self, row)

    local function setKey(k: Enum.KeyCode?, silent: boolean?)
        key = k
        render()
        if not silent and opts.Callback then Util.safeCall(opts.Callback, key) end
    end

    self._janitor:Add(root.MouseButton1Click:Connect(function()
        if self._disabled then return end
        listening = not listening
        render()
    end))

    self._janitor:Add(UserInputService.InputBegan:Connect(function(input, processed)
        if listening then
            if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
            listening = false
            if input.KeyCode == Enum.KeyCode.Escape or input.KeyCode == Enum.KeyCode.Backspace then
                setKey(nil, false)
            else
                setKey(input.KeyCode, false)
            end
            return
        end
        if self._disabled or not key or input.KeyCode ~= key then return end
        if UserInputService:GetFocusedTextBox() then return end
        if mode == "toggle" then
            active = not active
            render()
            if opts.OnTrigger then Util.safeCall(opts.OnTrigger, active) end
        elseif mode == "hold" then
            active = true
            render()
            if opts.OnTrigger then Util.safeCall(opts.OnTrigger, true) end
        else
            Anim.tween(pillStroke, { Color = theme:GetCurrent().Accent }, 0.05)
            task.delay(0.15, function() if not listening then Anim.tween(pillStroke, { Color = theme:GetCurrent().Border }, 0.2) end end)
            if opts.OnTrigger then Util.safeCall(opts.OnTrigger, true) end
        end
    end))
    self._janitor:Add(UserInputService.InputEnded:Connect(function(input)
        if mode == "hold" and active and key and input.KeyCode == key then
            active = false
            render()
            if opts.OnTrigger then Util.safeCall(opts.OnTrigger, false) end
        end
    end))

    self._applyDisabled = function(d)
        row.Title.TextTransparency = d and 0.55 or 0
        keyLabel.TextTransparency = d and 0.5 or 0
    end
    self._applyDisabled(self._disabled)

    function self:Set(v, silent) setKey(keyFromValue(v), silent) end
    function self:Get() return key end
    function self:Reset() setKey(keyFromValue(opts.Default), false) end
    function self:SetKey(k) setKey(keyFromValue(k), false) end
    function self:SetMode(m) mode = string.lower(m or "press"); active = false; render() end
    function self:IsActive() return active end

    window._config:Register(flag, {
        Get = function() return key and key.Name or nil end,
        Set = function(v, silent) setKey(keyFromValue(v), silent) end,
        Default = key and key.Name or nil,
    })

    section:_add(self, root)
    return self
end

-- ----- Label -----

function Components.Label(section, opts)
    opts = opts or {}
    local window = section._window
    local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Label" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundTransparency = 1, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.padding(root, 2, 4, 2, 4)
    local lbl = Prim.label(opts.Text or opts.Name or "", opts.TextSize or 12, opts.Font or FONT_MEDIUM)
    lbl.Size = UDim2.new(1, 0, 0, 0)
    lbl.AutomaticSize = Enum.AutomaticSize.Y
    lbl.TextWrapped = true
    lbl.TextTruncate = Enum.TextTruncate.None
    lbl.Parent = root
    self._labelInst = lbl
    makeThemeable(self, theme, function(t) lbl.TextColor3 = opts.Color or t.TextSecondary end)
    function self:Set(text) lbl.Text = tostring(text) end
    function self:Get() return lbl.Text end
    function self:Reset() lbl.Text = opts.Text or opts.Name or "" end
    self._root = root
    section:_add(self, root)
    return self
end

-- ----- Paragraph -----

function Components.Paragraph(section, opts)
    opts = opts or {}
    local window = section._window
    local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Paragraph" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = Color3.new(1, 1, 1), LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 7)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)
    Prim.padding(root, 10, 12, 12, 12)
    Prim.listLayout(root, 4)
    local title = Prim.label(opts.Name or opts.Title or "", 13, FONT_BOLD)
    title.Size = UDim2.new(1, 0, 0, 16); title.LayoutOrder = 1; title.Parent = root
    title.Visible = title.Text ~= ""
    local body = Prim.label(opts.Text or opts.Content or "", 12, FONT_BODY)
    body.Size = UDim2.new(1, 0, 0, 0); body.AutomaticSize = Enum.AutomaticSize.Y
    body.TextWrapped = true; body.TextTruncate = Enum.TextTruncate.None
    body.TextYAlignment = Enum.TextYAlignment.Top; body.LayoutOrder = 2; body.Parent = root
    self._labelInst = title
    self._descInst = body
    makeThemeable(self, theme, function(t)
        Prim.setGradient(grad, t.CardTop, t.Component); stroke.Color = t.Border
        title.TextColor3 = t.Text; body.TextColor3 = t.TextSecondary
    end)
    function self:Set(text) body.Text = tostring(text) end
    function self:Get() return body.Text end
    function self:Reset() body.Text = opts.Text or opts.Content or "" end
    function self:SetTitle(text) title.Text = tostring(text or ""); title.Visible = title.Text ~= "" end
    self._root = root
    section:_add(self, root)
    return self
end

-- ----- Divider -----

function Components.Divider(section, opts)
    opts = opts or {}
    local window = section._window
    local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Divider" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, opts.Text and 18 or 9), BackgroundTransparency = 1,
        LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    local line = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5),
        Size = UDim2.new(1, 0, 0, 1), BorderSizePixel = 0, Parent = root })
    local text
    if opts.Text then
        text = Prim.label(string.upper(opts.Text), 10, FONT_BOLD)
        text.AutomaticSize = Enum.AutomaticSize.X
        text.Size = UDim2.fromOffset(0, 18)
        text.Position = UDim2.fromOffset(8, 0)
        text.TextTruncate = Enum.TextTruncate.None
        Prim.padding(text, 0, 6, 0, 6)
        text.BackgroundTransparency = 0
        text.Parent = root
    end
    makeThemeable(self, theme, function(t)
        line.BackgroundColor3 = t.Border
        if text then text.TextColor3 = t.TextMuted; text.BackgroundColor3 = t.Background end
    end)
    function self:Set() end
    function self:Get() return nil end
    function self:Reset() end
    self._root = root
    section:_add(self, root)
    return self
end

-- ----- Spacer -----

function Components.Spacer(section, opts)
    opts = opts or {}
    local self = setmetatable({ _window = section._window, _parentSection = section, _type = "Spacer" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, opts.Size or opts.Height or 8),
        BackgroundTransparency = 1, LayoutOrder = opts.LayoutOrder or 0 })
    function self:Set(h) root.Size = UDim2.new(1, 0, 0, tonumber(h) or 8) end
    function self:Get() return root.Size.Y.Offset end
    function self:Reset() root.Size = UDim2.new(1, 0, 0, opts.Size or opts.Height or 8) end
    self._root = root
    section:_add(self, root)
    return self
end
-- ============================================================================
-- SECTION 16: COMPONENTS — Advanced (ProgressBar, Badge, Status, StatCard, Graphs,
--                                     Radio, Segmented, Image, InfoCard, Table, Tree)
-- ============================================================================

local defaultOptionText = optionText

function Components.ProgressBar(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "ProgressBar" }, {})
    attachBase(self, opts)
    local val = Util.clamp(tonumber(opts.Default) or 0, 0, 1)
    local row = makeRow(self, section, opts, { Height = 52, Header = 32, Right = UDim.new(0, 48) })
    local pct = Prim.label("0%", 12, FONT_BOLD)
    pct.TextXAlignment = Enum.TextXAlignment.Right; pct.Size = UDim2.fromScale(1, 1); pct.Parent = row.Right
    local track = Util.new("Frame", { Position = UDim2.new(0, 12, 0, 34), Size = UDim2.new(1, -24, 0, 6), Parent = row.Root })
    Prim.corner(track, 3)
    local fill = Util.new("Frame", { Size = UDim2.fromScale(val, 1), BackgroundColor3 = Color3.new(1, 1, 1), Parent = track })
    Prim.corner(fill, 3)
    local grad = Prim.gradient(fill, Color3.new(), Color3.new(), 0)
    row.Extra = function(t)
        track.BackgroundColor3 = t.Secondary
        Prim.setGradient(grad, t.AccentDark, t.AccentHover)
        pct.TextColor3 = t.AccentHover
    end
    bindRowTheme(self, row)
    function self:Set(v)
        val = Util.clamp(tonumber(v) or 0, 0, 1)
        Anim.tween(fill, { Size = UDim2.fromScale(val, 1) }, 0.25)
        pct.Text = string.format("%d%%", math.floor(val * 100 + 0.5))
    end
    function self:Get() return val end
    function self:Reset() self:Set(opts.Default or 0) end
    self:Set(val)
    section:_add(self, row.Root)
    return self
end

function Components.Badge(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Badge" }, {})
    attachBase(self, opts)
    local color = opts.Color or theme:GetCurrent().Accent
    local root = Util.new("TextLabel", {
        Size = UDim2.fromOffset(opts.Width or 48, 20),
        BackgroundColor3 = color,
        Font = FONT_MEDIUM, TextSize = 11,
        Text = opts.Text or "NEW",
        TextColor3 = theme:GetCurrent().AccentText,
        LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible,
    })
    Prim.corner(root, 10); Prim.padding(root, 0, 8)
    function self:Set(t) root.Text = tostring(t) end
    function self:Get() return root.Text end
    self._root = root
    section:_add(self, root)
    return self
end

function Components.StatusIndicator(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "StatusIndicator" }, {})
    attachBase(self, opts)
    local kind = opts.Status or "info"
    local statusColors = { success = theme:GetCurrent().Success, warning = theme:GetCurrent().Warning, error = theme:GetCurrent().Error, info = theme:GetCurrent().Info }
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    local dot = Util.new("Frame", { Size = UDim2.fromOffset(8, 8), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = statusColors[kind], Parent = root })
    Prim.corner(dot, 4)
    local lbl = Prim.label(opts.Name or "", 12); lbl.Position = UDim2.new(0, 14, 0, 0); lbl.Size = UDim2.new(1, -14, 1, 0); lbl.TextColor3 = theme:GetCurrent().Text; lbl.Parent = root
    self._labelInst = lbl
    makeThemeable(self, theme, function(t) lbl.TextColor3 = t.Text; local c = { success = t.Success, warning = t.Warning, error = t.Error, info = t.Info }; dot.BackgroundColor3 = c[kind] end)
    function self:SetStatus(k) kind = k; local c = { success = theme:GetCurrent().Success, warning = theme:GetCurrent().Warning, error = theme:GetCurrent().Error, info = theme:GetCurrent().Info }; dot.BackgroundColor3 = c[k] or theme:GetCurrent().Info end
    self._root = root
    section:_add(self, root)
    return self
end

function Components.Image(section, opts)
    opts = opts or {}
    local window = section._window
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Image" }, {})
    attachBase(self, opts)
    local root = Util.new("ImageLabel", {
        Size = opts.Size or UDim2.new(1, 0, 0, 120),
        BackgroundTransparency = 1,
        Image = resolveIcon(opts.Image) or "",
        ScaleType = opts.ScaleType or Enum.ScaleType.Fit,
        LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible,
    })
    if opts.Corner then Prim.corner(root, opts.Corner) end
    function self:Set(id) root.Image = resolveIcon(id) or "" end
    function self:Get() return root.Image end
    self._root = root
    section:_add(self, root)
    return self
end

function Components.ImageButton(section, opts)
    opts = opts or {}
    local window = section._window
    local self = setmetatable({ _window = window, _parentSection = section, _type = "ImageButton" }, {})
    attachBase(self, opts)
    local root = Util.new("ImageButton", {
        Size = opts.Size or UDim2.new(1, 0, 0, 80),
        BackgroundTransparency = 1,
        Image = resolveIcon(opts.Image) or "",
        AutoButtonColor = false,
        LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible,
    })
    if opts.Corner then Prim.corner(root, opts.Corner) end
    root.MouseButton1Click:Connect(function() if not self._disabled and opts.Callback then Util.safeCall(opts.Callback) end end)
    function self:Set(id) root.Image = resolveIcon(id) or "" end
    self._root = root
    section:_add(self, root)
    return self
end

function Components.StatCard(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "StatCard" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = opts.Size or UDim2.new(1, 0, 0, opts.Subtitle and 74 or 62),
        BackgroundColor3 = Color3.new(1, 1, 1), LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 8)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)
    Prim.padding(root, 10, 12, 10, 12)
    local label = Prim.label(string.upper(opts.Name or ""), 10, FONT_BOLD)
    label.Size = UDim2.new(1, -30, 0, 12); label.Parent = root
    local value = Prim.label(tostring(opts.Value or "—"), 20, FONT_BOLD)
    value.Position = UDim2.fromOffset(0, 16); value.Size = UDim2.new(1, -30, 0, 24); value.Parent = root
    local sub
    if opts.Subtitle then
        sub = Prim.label(opts.Subtitle, 11, FONT_MEDIUM)
        sub.Position = UDim2.fromOffset(0, 40); sub.Size = UDim2.new(1, 0, 0, 14); sub.Parent = root
    end
    local tile, tileIcon, tileStroke
    if opts.Icon then
        tile, tileIcon, tileStroke = Prim.tile(resolveIcon(opts.Icon), 26, root)
        tile.AnchorPoint = Vector2.new(1, 0); tile.Position = UDim2.fromScale(1, 0)
    end
    self._labelInst = label
    makeThemeable(self, theme, function(t)
        Prim.setGradient(grad, t.CardTop, t.Component); stroke.Color = t.Border
        label.TextColor3 = t.TextMuted; value.TextColor3 = t.Text
        if sub then sub.TextColor3 = t.TextSecondary end
        if tile then tile.BackgroundColor3 = t.AccentMuted; tileStroke.Color = t.Accent; tileIcon.ImageColor3 = t.AccentHover end
    end)
    function self:Set(v) value.Text = tostring(v == nil and "—" or v) end
    function self:SetSubtitle(s) if sub then sub.Text = tostring(s or "") end end
    function self:Get() return value.Text end
    function self:Reset() value.Text = tostring(opts.Value or "—") end
    self._root = root
    section:_add(self, root)
    return self
end

-- Bar history graph. Bars are pooled and resized, so frequent updates do not
-- create new instances.
function Components.LineGraph(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "LineGraph" }, {})
    attachBase(self, opts)
    local height = opts.Height or 56
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, height + 34), BackgroundColor3 = Color3.new(1, 1, 1),
        LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 8)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)
    Prim.padding(root, 10, 12, 10, 12)
    local title = Prim.label(string.upper(opts.Name or ""), 10, FONT_BOLD)
    title.Size = UDim2.new(1, -60, 0, 12); title.Parent = root
    local latest = Prim.label("", 11, FONT_BOLD)
    latest.AnchorPoint = Vector2.new(1, 0); latest.Position = UDim2.fromScale(1, 0); latest.Size = UDim2.fromOffset(60, 12)
    latest.TextXAlignment = Enum.TextXAlignment.Right; latest.Parent = root
    self._labelInst = title
    local area = Util.new("Frame", { Position = UDim2.fromOffset(0, 18), Size = UDim2.new(1, 0, 1, -18), BackgroundTransparency = 1, Parent = root })
    local bars: {Frame} = {}
    local lastData = opts.Data or {}

    local function render(data)
        lastData = data or {}
        local t = theme:GetCurrent()
        local n = #lastData
        for i = n + 1, #bars do bars[i].Visible = false end
        if n == 0 then latest.Text = ""; return end
        local mx = 0
        for _, v in ipairs(lastData) do if v > mx then mx = v end end
        if mx <= 0 then mx = 1 end
        for i, v in ipairs(lastData) do
            local bar = bars[i]
            if not bar then
                bar = Util.new("Frame", { AnchorPoint = Vector2.new(0, 1), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, Parent = area })
                Prim.corner(bar, 2)
                Prim.gradient(bar, Color3.new(), Color3.new(), 90)
                bars[i] = bar
            end
            bar.Visible = true
            bar.Position = UDim2.new((i - 1) / n, 1, 1, 0)
            bar.Size = UDim2.new(1 / n, -2, math.max(0.04, v / mx), 0)
            local g = bar:FindFirstChildOfClass("UIGradient")
            if g then Prim.setGradient(g, t.AccentHover, t.AccentDark) end
            bar.BackgroundTransparency = i == n and 0 or 0.35
        end
        local last = lastData[n]
        latest.Text = (opts.Format and opts.Format(last)) or tostring(math.floor(last + 0.5))
    end
    makeThemeable(self, theme, function(t)
        Prim.setGradient(grad, t.CardTop, t.Component); stroke.Color = t.Border
        title.TextColor3 = t.TextMuted; latest.TextColor3 = t.AccentHover
        render(lastData)
    end)
    function self:SetData(data) render(data) end
    function self:Set(data) render(data) end
    function self:Get() return lastData end
    function self:Reset() render(opts.Data or {}) end
    self._root = root
    section:_add(self, root)
    return self
end

Components.BarGraph = Components.LineGraph

function Components.Radio(section, opts)
    opts = opts or {}
    opts.Options = opts.Options or {}
    opts.Name = opts.Name or "Radio"
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Radio" }, {})
    attachBase(self, opts)
    local value = opts.Default
    local flag = opts.Flag or Util.uid("radio")
    local n = #opts.Options
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 20 + n * 28), BackgroundColor3 = theme:GetCurrent().Component, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 6); local stroke = Prim.stroke(root, theme:GetCurrent().Border, 1); Prim.padding(root, 8, 12)
    local title = Prim.label(opts.Name, 12, FONT_MEDIUM); title.Size = UDim2.new(1, 0, 0, 14); title.TextColor3 = theme:GetCurrent().TextSecondary; title.Parent = root
    self._labelInst = title
    local list = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, 0, 0, 16), Size = UDim2.new(1, 0, 1, -16), Parent = root })
    Prim.listLayout(list, 2)
    local rows = {}
    local function render()
        for opt, row in pairs(rows) do
            local dot = row:FindFirstChild("Dot")
            if dot then dot.BackgroundColor3 = (value == opt) and theme:GetCurrent().Accent or theme:GetCurrent().Secondary end
            local ring = row:FindFirstChild("Ring")
            if ring then (ring:FindFirstChildOfClass("UIStroke") or {}).Color = (value == opt) and theme:GetCurrent().Accent or theme:GetCurrent().Border end
        end
    end
    for i, opt in ipairs(opts.Options) do
        local row = Util.new("TextButton", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1, Text = "", AutoButtonColor = false, LayoutOrder = i, Parent = list })
        local ring = Util.new("Frame", { Name = "Ring", Size = UDim2.fromOffset(14, 14), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = theme:GetCurrent().Component, Parent = row })
        Prim.corner(ring, 7); Prim.stroke(ring, theme:GetCurrent().Border, 1)
        local dot = Util.new("Frame", { Name = "Dot", Size = UDim2.fromOffset(6, 6), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = theme:GetCurrent().Secondary, Parent = ring })
        Prim.corner(dot, 3)
        local lab = Prim.label(defaultOptionText(opt), 12); lab.Position = UDim2.new(0, 22, 0, 0); lab.Size = UDim2.new(1, -22, 1, 0); lab.TextColor3 = theme:GetCurrent().Text; lab.Parent = row
        row.MouseButton1Click:Connect(function()
            if self._disabled then return end
            value = opt; render()
            if opts.Callback then Util.safeCall(opts.Callback, value) end
        end)
        rows[opt] = row
    end
    render()
    makeThemeable(self, theme, function(t) root.BackgroundColor3 = t.Component; stroke.Color = t.Border; title.TextColor3 = t.TextSecondary; render() end)
    function self:Set(v, silent) value = v; render(); if not silent and opts.Callback then Util.safeCall(opts.Callback, v) end end
    function self:Get() return value end
    function self:Reset() value = opts.Default; render() end
    window._config:Register(flag, { Get = function() return value end, Set = function(v, silent) self:Set(v, silent) end, Default = opts.Default })
    self._root = root
    section:_add(self, root)
    return self
end

function Components.Segmented(section, opts)
    opts = opts or {}
    opts.Options = opts.Options or {}
    opts.Name = opts.Name or "Segmented"
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Segmented" }, {})
    attachBase(self, opts)
    local value = opts.Default or opts.Options[1]
    local flag = opts.Flag or Util.uid("seg")
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 52), BackgroundColor3 = theme:GetCurrent().Component, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 6); local stroke = Prim.stroke(root, theme:GetCurrent().Border, 1); Prim.padding(root, 8, 12)
    local title = Prim.label(opts.Name, 12, FONT_MEDIUM); title.Size = UDim2.new(1, 0, 0, 14); title.TextColor3 = theme:GetCurrent().TextSecondary; title.Parent = root
    self._labelInst = title
    local container = Util.new("Frame", { Position = UDim2.new(0, 0, 0, 18), Size = UDim2.new(1, 0, 0, 24), BackgroundColor3 = theme:GetCurrent().Secondary, Parent = root })
    Prim.corner(container, 5)
    local layout = Prim.listLayout(container, 0, true)
    Prim.padding(container, 2)
    local btns = {}
    local function render()
        for opt, b in pairs(btns) do
            if value == opt then
                b.BackgroundColor3 = theme:GetCurrent().Accent; b.BackgroundTransparency = 0
            else
                b.BackgroundTransparency = 1
            end
            local lb = b:FindFirstChildWhichIsA("TextLabel")
            if lb then lb.TextColor3 = (value == opt) and theme:GetCurrent().AccentText or theme:GetCurrent().TextSecondary end
        end
    end
    for i, opt in ipairs(opts.Options) do
        local b = Util.new("TextButton", { Size = UDim2.new(1 / #opts.Options, -2, 1, -4), BackgroundTransparency = 1, Text = "", AutoButtonColor = false, LayoutOrder = i, Parent = container })
        Prim.corner(b, 4)
        local lb = Prim.label(defaultOptionText(opt), 11, FONT_MEDIUM); lb.TextXAlignment = Enum.TextXAlignment.Center; lb.Size = UDim2.fromScale(1, 1); lb.TextColor3 = theme:GetCurrent().TextMuted; lb.Parent = b
        b.MouseButton1Click:Connect(function()
            if self._disabled then return end
            value = opt; render()
            if opts.Callback then Util.safeCall(opts.Callback, value) end
        end)
        btns[opt] = b
    end
    render()
    makeThemeable(self, theme, function(t) root.BackgroundColor3 = t.Component; stroke.Color = t.Border; title.TextColor3 = t.TextSecondary; container.BackgroundColor3 = t.Secondary; render() end)
    function self:Set(v, silent) value = v; render(); if not silent and opts.Callback then Util.safeCall(opts.Callback, v) end end
    function self:Get() return value end
    function self:Reset() value = opts.Default or opts.Options[1]; render() end
    window._config:Register(flag, { Get = function() return value end, Set = function(v, silent) self:Set(v, silent) end, Default = opts.Default })
    self._root = root
    section:_add(self, root)
    return self
end

function Components.InfoCard(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "InfoCard" }, {})
    attachBase(self, opts)
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = Color3.new(1, 1, 1), LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 8)
    local stroke = Prim.stroke(root, Color3.new(), 1)
    local grad = Prim.gradient(root, Color3.new(), Color3.new(), 90)
    Prim.padding(root, 12, 12, 12, 12)
    local x = 0
    local tile, tileIcon, tileStroke
    if opts.Icon then
        tile, tileIcon, tileStroke = Prim.tile(resolveIcon(opts.Icon), 32, root)
        x = 44
    end
    local body = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(x, 0),
        Size = UDim2.new(1, -x, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = root })
    Prim.listLayout(body, 3)
    local title = Prim.label(opts.Name or opts.Title or "", 13, FONT_BOLD)
    title.Size = UDim2.new(1, 0, 0, 16); title.LayoutOrder = 1; title.Parent = body
    local desc = Prim.label(opts.Description or "", 12, FONT_BODY)
    desc.Size = UDim2.new(1, 0, 0, 0); desc.AutomaticSize = Enum.AutomaticSize.Y; desc.TextWrapped = true
    desc.TextTruncate = Enum.TextTruncate.None; desc.TextYAlignment = Enum.TextYAlignment.Top; desc.LayoutOrder = 2; desc.Parent = body
    self._labelInst = title
    self._descInst = desc
    makeThemeable(self, theme, function(t)
        if opts.Accent then
            Prim.setGradient(grad, t.Component:Lerp(t.Accent, 0.16), t.Component)
            grad.Rotation = 0
            stroke.Color = t.Accent:Lerp(t.Border, 0.5)
        else
            Prim.setGradient(grad, t.CardTop, t.Component); stroke.Color = t.Border
        end
        title.TextColor3 = t.Text; desc.TextColor3 = t.TextSecondary
        if tile then tile.BackgroundColor3 = t.AccentMuted; tileStroke.Color = t.Accent; tileIcon.ImageColor3 = t.AccentHover end
    end)
    function self:Set(text) desc.Text = tostring(text or "") end
    function self:Get() return desc.Text end
    function self:Reset() desc.Text = opts.Description or "" end
    self._root = root
    section:_add(self, root)
    return self
end

function Components.Table(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "Table" }, {})
    attachBase(self, opts)
    local cols = opts.Columns or {}
    local rows = opts.Rows or {}
    local rowH = opts.RowHeight or 24
    local headerH = 24
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, headerH + rowH * math.max(1, #rows) + 4), BackgroundColor3 = theme:GetCurrent().Component, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 6); local stroke = Prim.stroke(root, theme:GetCurrent().Border, 1); Prim.padding(root, 4, 8)
    local function render()
        for _, c in ipairs(root:GetChildren()) do if c:IsA("Frame") or c:IsA("TextLabel") then c:Destroy() end end
        local header = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, headerH), Parent = root })
        for i, name in ipairs(cols) do
            local cl = Prim.label(name, 11, FONT_MEDIUM); cl.Size = UDim2.new(1 / #cols, 0, 1, 0); cl.Position = UDim2.new((i - 1) / #cols, 0, 0, 0); cl.TextColor3 = theme:GetCurrent().TextMuted; cl.Parent = header
        end
        for r, row in ipairs(rows) do
            local line = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, 0, 0, headerH + (r - 1) * rowH), Size = UDim2.new(1, 0, 0, rowH), Parent = root })
            for i = 1, #cols do
                local cl = Prim.label(tostring(row[i] or ""), 12); cl.Size = UDim2.new(1 / #cols, 0, 1, 0); cl.Position = UDim2.new((i - 1) / #cols, 0, 0, 0); cl.TextColor3 = theme:GetCurrent().Text; cl.Parent = line
            end
            if r < #rows then
                local sep = Util.new("Frame", { Position = UDim2.new(0, 0, 0, headerH + r * rowH - 1), Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = theme:GetCurrent().BorderSubtle, Parent = root })
            end
        end
    end
    render()
    makeThemeable(self, theme, function(t) root.BackgroundColor3 = t.Component; stroke.Color = t.Border; render() end)
    function self:SetRows(newRows) rows = newRows; root.Size = UDim2.new(1, 0, 0, headerH + rowH * math.max(1, #rows) + 4); render() end
    function self:SetColumns(newCols) cols = newCols; render() end
    self._root = root
    section:_add(self, root)
    return self
end

-- Simple scrollable list / searchable list.
function Components.List(section, opts)
    opts = opts or {}
    local window = section._window; local theme = window._theme
    local self = setmetatable({ _window = window, _parentSection = section, _type = "List" }, {})
    attachBase(self, opts)
    local items = opts.Items or {}
    local filter = ""
    local height = opts.Height or 160
    local allowSearch = opts.Search == true
    local root = Util.new("Frame", { Size = UDim2.new(1, 0, 0, height + (allowSearch and 32 or 0) + 8), BackgroundColor3 = theme:GetCurrent().Component, LayoutOrder = opts.LayoutOrder or 0, Visible = self._visible })
    Prim.corner(root, 6); local stroke = Prim.stroke(root, theme:GetCurrent().Border, 1); Prim.padding(root, 6, 8)
    local sb
    if allowSearch then
        sb = Util.new("TextBox", { Size = UDim2.new(1, 0, 0, 26), BackgroundColor3 = theme:GetCurrent().Secondary, Font = Enum.Font.Gotham, TextSize = 12, Text = "", PlaceholderText = "Search…", TextColor3 = theme:GetCurrent().Text, PlaceholderColor3 = theme:GetCurrent().TextMuted, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left, Parent = root })
        Prim.corner(sb, 4); Prim.padding(sb, 0, 8)
    end
    local sf = Prim.scroller(); sf.Position = UDim2.new(0, 0, 0, allowSearch and 32 or 0); sf.Size = UDim2.new(1, 0, 1, (allowSearch and -32 or 0)); sf.Parent = root
    Prim.listLayout(sf, 2)
    local function rebuild()
        for _, c in ipairs(sf:GetChildren()) do if c:IsA("TextButton") or c:IsA("TextLabel") then c:Destroy() end end
        local shown = 0
        for i, item in ipairs(items) do
            local text = type(item) == "table" and (item.Text or item.Name or tostring(item[1])) or tostring(item)
            if filter == "" or text:lower():find(filter:lower(), 1, true) then
                shown += 1
                local b = Util.new("TextButton", { Size = UDim2.new(1, 0, 0, 24), BackgroundColor3 = theme:GetCurrent().Secondary, AutoButtonColor = false, Text = "", LayoutOrder = shown, Parent = sf })
                Prim.corner(b, 4)
                local lab = Prim.label(text, 12); lab.Position = UDim2.new(0, 10, 0, 0); lab.Size = UDim2.new(1, -20, 1, 0); lab.TextColor3 = theme:GetCurrent().Text; lab.Parent = b
                b.MouseButton1Click:Connect(function() if opts.OnSelect then Util.safeCall(opts.OnSelect, item, i) end end)
            end
        end
        if shown == 0 then
            local e = Prim.label("No items", 12); e.TextXAlignment = Enum.TextXAlignment.Center; e.Size = UDim2.new(1, 0, 0, 24); e.TextColor3 = theme:GetCurrent().TextMuted; e.Parent = sf
        end
    end
    if sb then sb:GetPropertyChangedSignal("Text"):Connect(function() filter = sb.Text; rebuild() end) end
    makeThemeable(self, theme, function(t) root.BackgroundColor3 = t.Component; stroke.Color = t.Border; rebuild() end)
    rebuild()
    function self:SetItems(newItems) items = newItems; rebuild() end
    function self:AddItem(it) table.insert(items, it); rebuild() end
    function self:RemoveItem(i) table.remove(items, i); rebuild() end
    self._root = root
    section:_add(self, root)
    return self
end

-- ============================================================================
-- SECTION 17: COLOR PICKER + COLOR WHEEL
-- ============================================================================

local ColorUtil = {}

function ColorUtil.rgbToHsv(c: Color3): (number, number, number)
    local r, g, b = c.R, c.G, c.B
    local mx = math.max(r, g, b); local mn = math.min(r, g, b)
    local d = mx - mn
    local h
    if d == 0 then h = 0
    elseif mx == r then h = ((g - b) / d) % 6
    elseif mx == g then h = ((b - r) / d) + 2
    else h = ((r - g) / d) + 4 end
    h = (h / 6) % 1
    if h < 0 then h = h + 1 end
    local s = mx == 0 and 0 or (d / mx)
    local v = mx
    return h, s, v
end

function ColorUtil.hsvToRgb(h: number, s: number, v: number): Color3
    return Color3.fromHSV(h, s, v)
end

local function makeColorPicker(section, opts)
    opts = opts or {}
    opts.Name = opts.Name or "Color"
    local window = section._window; local theme = window._theme

    local self = setmetatable({ _window = window, _parentSection = section, _type = "ColorPicker" }, {})
    attachBase(self, opts)

    local flag = opts.Flag or Util.uid("color")
    local color = opts.Default or Color3.fromRGB(139, 92, 246)
    local alpha = opts.Alpha ~= false and (type(opts.DefaultAlpha) == "number" and opts.DefaultAlpha or 1) or 1
    local recentColors = opts.Recent or {}

    local row = makeRow(self, section, opts, { Right = UDim.new(0, 74), Clickable = true })
    local root = row.Root

    local swatch = Util.new("TextButton", {
        BackgroundColor3 = color, Size = UDim2.fromScale(1, 1), AutoButtonColor = false, Text = "", Parent = row.Right,
    })
    Prim.corner(swatch, 6)
    local swatchStroke = Prim.stroke(swatch, theme:GetCurrent().BorderLight, 1)
    local hexLbl = Prim.label(Util.toHex(color), 11, FONT_BOLD)
    hexLbl.TextXAlignment = Enum.TextXAlignment.Center; hexLbl.Size = UDim2.fromScale(1, 1); hexLbl.Parent = swatch

    local popup

    local function updateSwatch()
        swatch.BackgroundColor3 = color
        hexLbl.Text = Util.toHex(color)
        -- Choose text color for contrast against swatch
        local y = 0.299 * color.R + 0.587 * color.G + 0.114 * color.B
        hexLbl.TextColor3 = y > 0.6 and Color3.new(0, 0, 0) or Color3.new(1, 1, 1)
    end
    updateSwatch()

    row.Extra = function(t) swatchStroke.Color = t.BorderLight end
    bindRowTheme(self, row)

    local function closePopup()
        if popup then popup:Destroy(); popup = nil end
    end

    local function pushRecent(c)
        for i = #recentColors, 1, -1 do if recentColors[i] == c then table.remove(recentColors, i) end end
        table.insert(recentColors, 1, c)
        while #recentColors > 8 do table.remove(recentColors) end
    end

    local function openPicker()
        if popup then closePopup(); return end
        local layer = window._overlay
        local pickW, pickH = 270, 340
        local absP = root.AbsolutePosition
        local lp = layer.AbsolutePosition
        local x = absP.X - lp.X
        local y = absP.Y + root.AbsoluteSize.Y + 6 - lp.Y
        if y + pickH > layer.AbsoluteSize.Y then y = absP.Y - lp.Y - pickH - 6 end
        if x + pickW > layer.AbsoluteSize.X then x = layer.AbsoluteSize.X - pickW - 4 end

        popup = Util.new("Frame", {
            Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(pickW, pickH),
            BackgroundColor3 = theme:GetCurrent().Elevated, Parent = layer, ZIndex = 60,
        })
        Prim.corner(popup, 10); local popupStroke = Prim.stroke(popup, theme:GetCurrent().Accent, 1); popupStroke.Transparency = 0.45; Prim.padding(popup, 12)

        local wheelSize = 150
        local wheel = Util.new("ImageButton", {
            Size = UDim2.fromOffset(wheelSize, wheelSize), AnchorPoint = Vector2.new(0.5, 0),
            Position = UDim2.new(0.5, 0, 0, 0), BackgroundTransparency = 1,
            AutoButtonColor = false, Image = "", ClipsDescendants = false, Parent = popup,
        })
        -- Hue/saturation wheel built from radial spokes. GUI objects rotate
        -- around their centre, so each spoke spans the full diameter and its
        -- gradient runs hue(h + 0.5) -> white (centre) -> hue(h). Saturation
        -- therefore rises linearly from the centre to the rim.
        local SPOKES = 90
        for i = 0, SPOKES - 1 do
            local hue = i / (SPOKES * 2)
            local spoke = Util.new("Frame", {
                AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
                Size = UDim2.fromOffset(wheelSize - 2, 4), BorderSizePixel = 0,
                BackgroundColor3 = Color3.new(1, 1, 1), Rotation = hue * 360 - 90, Parent = wheel,
            })
            local g = Instance.new("UIGradient")
            g.Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromHSV((hue + 0.5) % 1, 1, 1)),
                ColorSequenceKeypoint.new(0.5, Color3.new(1, 1, 1)),
                ColorSequenceKeypoint.new(1, Color3.fromHSV(hue, 1, 1)),
            })
            g.Parent = spoke
        end
        local centre = Util.new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
            Size = UDim2.fromOffset(10, 10), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 2, Parent = wheel,
        })
        Prim.corner(centre, 5)
        -- Brightness is shown by darkening the whole wheel.
        local shade = Util.new("Frame", {
            Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0),
            BackgroundTransparency = 1, ZIndex = 3, Parent = wheel,
        })
        Prim.corner(shade, wheelSize / 2)
        local rim = Util.new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
            Size = UDim2.fromOffset(wheelSize + 2, wheelSize + 2), BackgroundTransparency = 1, ZIndex = 4, Parent = wheel,
        })
        Prim.corner(rim, wheelSize / 2 + 1)
        local rimStroke = Prim.stroke(rim, theme:GetCurrent().Elevated, 3)

        -- Selection indicator.
        local indicator = Util.new("Frame", {
            Size = UDim2.fromOffset(10, 10),
            AnchorPoint = Vector2.new(0.5, 0.5),
            BackgroundColor3 = Color3.new(1, 1, 1),
            Parent = wheel, ZIndex = 70,
        })
        Prim.corner(indicator, 5); Prim.stroke(indicator, Color3.new(0, 0, 0), 1)

        local function placeIndicator(h, s)
            local cx = wheelSize / 2
            local cy = wheelSize / 2
            local r = s * (wheelSize / 2 - 2)
            local a = h * math.pi * 2 - math.pi / 2
            indicator.Position = UDim2.fromOffset(cx + math.cos(a) * r, cy + math.sin(a) * r)
        end

        local h, s, v = ColorUtil.rgbToHsv(color)
        placeIndicator(h, s)
        shade.BackgroundTransparency = v

        -- Brightness/value slider below wheel.
        local brightTrack = Util.new("Frame", {
            Position = UDim2.new(0, 0, 0, wheelSize + 14), Size = UDim2.new(1, 0, 0, 10),
            BackgroundColor3 = theme:GetCurrent().Secondary, Parent = popup, ZIndex = 61,
        })
        Prim.corner(brightTrack, 5)
        local brightFill = Util.new("Frame", { Size = UDim2.fromScale(v, 1), BackgroundColor3 = Color3.fromHSV(h, s, 1), Parent = brightTrack, ZIndex = 62 })
        Prim.corner(brightFill, 5)
        local brightKnob = Util.new("Frame", { Size = UDim2.fromOffset(12, 12), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(v, 0.5), BackgroundColor3 = Color3.new(1, 1, 1), Parent = brightTrack, ZIndex = 63 })
        Prim.corner(brightKnob, 6); Prim.stroke(brightKnob, Color3.new(0, 0, 0), 1)

        -- Alpha slider (optional).
        local alphaTrack, alphaKnob
        if opts.Alpha ~= false then
            alphaTrack = Util.new("Frame", {
                Position = UDim2.new(0, 0, 0, wheelSize + 32), Size = UDim2.new(1, 0, 0, 10),
                BackgroundColor3 = theme:GetCurrent().Secondary, Parent = popup, ZIndex = 61,
            })
            Prim.corner(alphaTrack, 5)
            alphaKnob = Util.new("Frame", { Size = UDim2.fromOffset(12, 12), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(alpha, 0.5), BackgroundColor3 = Color3.new(1, 1, 1), Parent = alphaTrack, ZIndex = 63 })
            Prim.corner(alphaKnob, 6); Prim.stroke(alphaKnob, Color3.new(0, 0, 0), 1)
        end

        -- Preview + previous
        local previewY = wheelSize + 50
        local preview = Util.new("Frame", { Position = UDim2.new(0, 0, 0, previewY), Size = UDim2.new(1, 0, 0, 24), BackgroundColor3 = color, Parent = popup, ZIndex = 61 })
        Prim.corner(preview, 4); Prim.stroke(preview, theme:GetCurrent().Border, 1)
        local prevBox = Util.new("Frame", { Position = UDim2.new(0, 0, 0, previewY), Size = UDim2.new(0.5, -2, 0, 24), BackgroundColor3 = color, Parent = popup, ZIndex = 62 })
        Prim.corner(prevBox, 4)
        local prevLabel = Prim.label("PREV", 10); prevLabel.TextXAlignment = Enum.TextXAlignment.Center; prevLabel.Size = UDim2.fromScale(1, 1); prevLabel.TextColor3 = Color3.new(1, 1, 1); prevLabel.Parent = prevBox

        -- HEX field
        local inputsY = previewY + 32
        local hexField = Util.new("TextBox", {
            Position = UDim2.new(0, 0, 0, inputsY), Size = UDim2.new(0.5, -4, 0, 22),
            BackgroundColor3 = theme:GetCurrent().Secondary, Font = FONT_MEDIUM, TextSize = 11,
            Text = Util.toHex(color), TextColor3 = theme:GetCurrent().Text, ClearTextOnFocus = false,
            Parent = popup, ZIndex = 61,
        })
        Prim.corner(hexField, 4); Prim.padding(hexField, 0, 6)

        local rgbField = Util.new("TextBox", {
            Position = UDim2.new(0.5, 0, 0, inputsY), Size = UDim2.new(0.5, 0, 0, 22),
            BackgroundColor3 = theme:GetCurrent().Secondary, Font = Enum.Font.Gotham, TextSize = 11,
            Text = string.format("%d, %d, %d", color.R * 255, color.G * 255, color.B * 255),
            TextColor3 = theme:GetCurrent().Text, ClearTextOnFocus = false,
            Parent = popup, ZIndex = 61,
        })
        Prim.corner(rgbField, 4); Prim.padding(rgbField, 0, 6)

        -- Recent colors
        local recentY = inputsY + 28
        local recentRow = Util.new("Frame", { Position = UDim2.new(0, 0, 0, recentY), Size = UDim2.new(1, 0, 0, 16), BackgroundTransparency = 1, Parent = popup, ZIndex = 61 })
        local layout = Prim.listLayout(recentRow, 4, true)
        for _, c in ipairs(recentColors) do
            local b = Util.new("TextButton", { Size = UDim2.fromOffset(16, 16), BackgroundColor3 = c, Text = "", Parent = recentRow, ZIndex = 62 })
            Prim.corner(b, 3); Prim.stroke(b, theme:GetCurrent().Border, 1)
            b.MouseButton1Click:Connect(function()
                color = c; h, s, v = ColorUtil.rgbToHsv(c); placeIndicator(h, s)
                hexField.Text = Util.toHex(c)
                rgbField.Text = string.format("%d, %d, %d", c.R * 255, c.G * 255, c.B * 255)
                preview.BackgroundColor3 = c; updateSwatch()
                if opts.Live and opts.Callback then Util.safeCall(opts.Callback, color) end
            end)
        end

        -- Action buttons
        local actY = recentY + 22
        local applyBtn = Util.new("TextButton", {
            Position = UDim2.new(0, 0, 0, actY), Size = UDim2.new(0.5, -4, 0, 24),
            BackgroundColor3 = theme:GetCurrent().Accent, Text = "Apply", AutoButtonColor = false,
            Font = FONT_MEDIUM, TextSize = 12, TextColor3 = theme:GetCurrent().AccentText,
            Parent = popup, ZIndex = 61,
        })
        Prim.corner(applyBtn, 4)
        local cancelBtn = Util.new("TextButton", {
            Position = UDim2.new(0.5, 0, 0, actY), Size = UDim2.new(0.5, 0, 0, 24),
            BackgroundColor3 = theme:GetCurrent().Secondary, Text = "Cancel", AutoButtonColor = false,
            Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = theme:GetCurrent().Text,
            Parent = popup, ZIndex = 61,
        })
        Prim.corner(cancelBtn, 4)

        local function rebuildFromHSV()
            color = ColorUtil.hsvToRgb(h, s, v)
            preview.BackgroundColor3 = color
            brightFill.BackgroundColor3 = Color3.fromHSV(h, s, 1)
            brightFill.Size = UDim2.fromScale(v, 1)
            brightKnob.Position = UDim2.fromScale(v, 0.5)
            hexField.Text = Util.toHex(color)
            rgbField.Text = string.format("%d, %d, %d", color.R * 255, color.G * 255, color.B * 255)
            placeIndicator(h, s)
            shade.BackgroundTransparency = v
            updateSwatch()
            if opts.Live and opts.Callback then Util.safeCall(opts.Callback, color) end
        end

        -- Interaction: wheel drag.
        local wheelDrag = false
        local function handleWheel(x, y2)
            local abs = wheel.AbsolutePosition
            local sz  = wheel.AbsoluteSize
            local cx = abs.X + sz.X / 2
            local cy = abs.Y + sz.Y / 2
            local dx = x - cx; local dy = y2 - cy
            local r = math.sqrt(dx * dx + dy * dy)
            local maxR = sz.X / 2 - 2
            local a = math.atan2(dy, dx) + math.pi / 2
            if a < 0 then a = a + math.pi * 2 end
            h = (a / (math.pi * 2)) % 1
            s = Util.clamp(r / maxR, 0, 1)
            rebuildFromHSV()
        end
        wheel.MouseButton1Down:Connect(function()
            wheelDrag = true
            local m = Util.pointer()
            handleWheel(m.X, m.Y)
        end)

        local brightDrag = false
        brightTrack.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                brightDrag = true
                local x = input.Position.X - brightTrack.AbsolutePosition.X
                v = Util.clamp(x / brightTrack.AbsoluteSize.X, 0, 1)
                rebuildFromHSV()
            end
        end)
        local alphaDrag = false
        if alphaTrack then
            alphaTrack.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    alphaDrag = true
                    local x = input.Position.X - alphaTrack.AbsolutePosition.X
                    alpha = Util.clamp(x / alphaTrack.AbsoluteSize.X, 0, 1)
                    alphaKnob.Position = UDim2.fromScale(alpha, 0.5)
                end
            end)
        end

        local moveConn = UserInputService.InputChanged:Connect(function(input)
            if input.UserInputType ~= Enum.UserInputType.MouseMovement and input.UserInputType ~= Enum.UserInputType.Touch then return end
            if wheelDrag then handleWheel(input.Position.X, input.Position.Y) end
            if brightDrag then
                local x = input.Position.X - brightTrack.AbsolutePosition.X
                v = Util.clamp(x / brightTrack.AbsoluteSize.X, 0, 1)
                rebuildFromHSV()
            end
            if alphaDrag and alphaTrack then
                local x = input.Position.X - alphaTrack.AbsolutePosition.X
                alpha = Util.clamp(x / alphaTrack.AbsoluteSize.X, 0, 1)
                alphaKnob.Position = UDim2.fromScale(alpha, 0.5)
            end
        end)
        local upConn = UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                wheelDrag = false; brightDrag = false; alphaDrag = false
            end
        end)

        hexField.FocusLost:Connect(function()
            local c = Util.fromHex(hexField.Text)
            if c then color = c; h, s, v = ColorUtil.rgbToHsv(c); rebuildFromHSV()
            else hexField.Text = Util.toHex(color) end
        end)
        rgbField.FocusLost:Connect(function()
            local r, g, b = rgbField.Text:match("(%d+)%s*,%s*(%d+)%s*,%s*(%d+)")
            if r then
                color = Color3.fromRGB(tonumber(r), tonumber(g), tonumber(b))
                h, s, v = ColorUtil.rgbToHsv(color); rebuildFromHSV()
            else rgbField.Text = string.format("%d, %d, %d", color.R * 255, color.G * 255, color.B * 255) end
        end)

        applyBtn.MouseButton1Click:Connect(function()
            pushRecent(color)
            if opts.Callback then Util.safeCall(opts.Callback, color) end
            closePopup()
            moveConn:Disconnect(); upConn:Disconnect()
        end)
        cancelBtn.MouseButton1Click:Connect(function()
            closePopup()
            moveConn:Disconnect(); upConn:Disconnect()
        end)

        popup:GetPropertyChangedSignal("Parent"):Connect(function()
            if not popup or not popup.Parent then
                moveConn:Disconnect(); upConn:Disconnect()
            end
        end)
    end

    self._janitor:Add(root.MouseButton1Click:Connect(function()
        if self._disabled then return end
        openPicker()
    end))
    self._janitor:Add(swatch.MouseButton1Click:Connect(function()
        if self._disabled then return end
        openPicker()
    end))
    self._janitor:Add(function() if popup then popup:Destroy() end end)

    function self:Set(c, silent)
        if type(c) == "string" then c = Util.fromHex(c) or color end
        if typeof(c) == "Color3" then color = c end
        updateSwatch()
        if not silent and opts.Callback then Util.safeCall(opts.Callback, color) end
    end
    function self:Get() return color end
    function self:Reset() self:Set(opts.Default or Color3.fromRGB(139, 92, 246), false) end
    function self:SetColor(c) self:Set(c, false) end

    window._config:Register(flag, {
        Get = function() return Util.toHex(color) end,
        Set = function(v, silent) local c = type(v) == "string" and Util.fromHex(v) or v; if c then self:Set(c, silent) end end,
        Default = opts.Default and Util.toHex(opts.Default) or nil,
    })

    self._root = root
    section:_add(self, root)
    return self
end

Components.ColorPicker = makeColorPicker

-- ============================================================================
-- SECTION 18: NOTIFICATION MANAGER
-- ============================================================================

local NotificationManager = {}
NotificationManager.__index = NotificationManager

local NOTIF_TYPES = {
    info    = { icon = "info",          color = "Info" },
    success = { icon = "check-circle",  color = "Success" },
    warning = { icon = "alert-triangle",color = "Warning" },
    error   = { icon = "alert-octagon", color = "Error" },
    loading = { icon = "loader",        color = "Accent" },
}

function NotificationManager.new(window)
    local self = setmetatable({
        _window = window,
        _layer  = nil,
        _notifs = {},
        _maxVisible = 5,
        _position = "top-right",
    }, NotificationManager)

    local layer = Util.new("Frame", {
        Name = "NotificationLayer",
        BackgroundTransparency = 1,
        Size = UDim2.fromScale(1, 1),
        ZIndex = 200,
        Parent = window._gui,
    })
    local list = Util.new("Frame", {
        Name = "List",
        BackgroundTransparency = 1,
        AnchorPoint = Vector2.new(1, 0),
        Position = UDim2.new(1, -12, 0, 12),
        Size = UDim2.new(0, 310, 1, -24),
        Parent = layer,
    })
    local layout = Prim.listLayout(list, 8)
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Right
    self._layer = layer; self._list = list; self._layout = layout
    return self
end

function NotificationManager:SetPosition(pos: string)
    self._position = pos
    self._layout.VerticalAlignment = pos:find("bottom") and Enum.VerticalAlignment.Bottom or Enum.VerticalAlignment.Top
    self._list.Size = UDim2.new(0, 310, 1, -24)
    local list = self._list
    if pos == "top-left" then list.AnchorPoint = Vector2.new(0, 0); list.Position = UDim2.new(0, 12, 0, 12)
    elseif pos == "bottom-right" then list.AnchorPoint = Vector2.new(1, 1); list.Position = UDim2.new(1, -12, 1, -12)
    elseif pos == "bottom-left" then list.AnchorPoint = Vector2.new(0, 1); list.Position = UDim2.new(0, 12, 1, -12)
    else list.AnchorPoint = Vector2.new(1, 0); list.Position = UDim2.new(1, -12, 0, 12) end
end

function NotificationManager:Notify(opts)
    opts = opts or {}
    if #self._list:GetChildren() - 1 >= self._maxVisible then
        -- Queue: shown when a slot frees up.
        self._queue = self._queue or {}
        table.insert(self._queue, opts)
        return { Close = function()
            for i, q in ipairs(self._queue) do if q == opts then table.remove(self._queue, i); break end end
        end }
    end
    local kind = string.lower(opts.Type or "info")
    local info = NOTIF_TYPES[kind] or NOTIF_TYPES.info
    local t = self._window._theme:GetCurrent()
    local tone = opts.Color or t[info.color] or t.Accent
    local hasActions = type(opts.Actions) == "table" and #opts.Actions > 0

    local card = Util.new("Frame", { Name = "Notification", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = Color3.new(1, 1, 1), LayoutOrder = self:_nextOrder(), ClipsDescendants = true, Parent = self._list })
    Prim.corner(card, 10)
    local stroke = Prim.stroke(card, tone, 1)
    stroke.Transparency = 0.5
    Prim.gradient(card, t.Elevated:Lerp(tone, 0.1), t.Elevated, 0)
    Prim.padding(card, 12, 12, hasActions and 12 or 14, 12)

    local tile, tileIcon, tileStroke = Prim.tile(resolveIcon(opts.Icon or info.icon), 30, card)
    tile.BackgroundColor3 = t.Elevated:Lerp(tone, 0.2); tileStroke.Color = tone; tileIcon.ImageColor3 = tone
    local spinTween
    if kind == "loading" then spinTween = spin(tileIcon) end

    local body = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(42, 0), Size = UDim2.new(1, -64, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y, Parent = card })
    Prim.listLayout(body, 3)
    local title = Prim.label(opts.Title or (kind:sub(1, 1):upper() .. kind:sub(2)), 13, FONT_BOLD)
    title.Size = UDim2.new(1, 0, 0, 16); title.TextColor3 = t.Text; title.LayoutOrder = 1; title.Parent = body
    if opts.Description and opts.Description ~= "" then
        local desc = Prim.label(opts.Description, 12, FONT_BODY)
        desc.Size = UDim2.new(1, 0, 0, 0); desc.AutomaticSize = Enum.AutomaticSize.Y; desc.TextWrapped = true
        desc.TextTruncate = Enum.TextTruncate.None; desc.TextColor3 = t.TextSecondary; desc.LayoutOrder = 2; desc.Parent = body
    end

    local close = Util.new("TextButton", { AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, 4, 0, -2),
        Size = UDim2.fromOffset(20, 20), BackgroundTransparency = 1, Text = "", Parent = card })
    local closeIcon = Prim.image(resolveIcon("x"), UDim2.fromOffset(13, 13))
    closeIcon.AnchorPoint = Vector2.new(0.5, 0.5); closeIcon.Position = UDim2.fromScale(0.5, 0.5); closeIcon.ImageColor3 = t.TextMuted; closeIcon.Parent = close

    local dismissed = false
    local function dismiss()
        if dismissed then return end
        dismissed = true
        if spinTween then spinTween:Cancel() end
        Anim.tween(card, { BackgroundTransparency = 1 }, 0.18)
        Anim.tween(stroke, { Transparency = 1 }, 0.18)
        for _, d in ipairs(card:GetDescendants()) do
            if d:IsA("TextLabel") or d:IsA("TextButton") then Anim.tween(d, { TextTransparency = 1, BackgroundTransparency = 1 }, 0.18)
            elseif d:IsA("ImageLabel") then Anim.tween(d, { ImageTransparency = 1 }, 0.18)
            elseif d:IsA("Frame") then Anim.tween(d, { BackgroundTransparency = 1 }, 0.18)
            elseif d:IsA("UIStroke") then Anim.tween(d, { Transparency = 1 }, 0.18) end
        end
        task.delay(0.2, function()
            if card.Parent then card:Destroy() end
            local q = self._queue and table.remove(self._queue, 1)
            if q then self:Notify(q) end
        end)
        if opts.OnClose then Util.safeCall(opts.OnClose) end
    end
    close.MouseButton1Click:Connect(dismiss)

    if hasActions then
        local row = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 26), LayoutOrder = 3, Parent = body })
        Prim.listLayout(row, 6, true)
        for i, a in ipairs(opts.Actions) do
            local b = Util.new("TextButton", { Size = UDim2.fromOffset(0, 26), AutomaticSize = Enum.AutomaticSize.X, AutoButtonColor = false,
                BackgroundColor3 = i == 1 and tone or t.Component, Font = FONT_BOLD, TextSize = 11, Text = a.Name or "OK",
                TextColor3 = i == 1 and t.AccentText or t.Text, LayoutOrder = i, Parent = row })
            Prim.corner(b, 6); Prim.padding(b, 0, 12, 0, 12)
            if i ~= 1 then Prim.stroke(b, t.Border, 1) end
            b.MouseButton1Click:Connect(function()
                if a.Callback then Util.safeCall(a.Callback) end
                if a.Close ~= false then dismiss() end
            end)
        end
    end

    local duration = opts.Duration
    if duration == nil then duration = kind == "error" and 7 or (kind == "loading" and 0 or 4) end
    if duration > 0 then
        local bar = Util.new("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.new(0, -12, 1, hasActions and 12 or 14),
            Size = UDim2.new(1, 24, 0, 2), BackgroundColor3 = tone, BorderSizePixel = 0, Parent = card })
        local tw = TweenService:Create(bar, TweenInfo.new(duration, Enum.EasingStyle.Linear), { Size = UDim2.new(0, 0, 0, 2) })
        tw:Play()
        task.delay(duration, dismiss)
    end

    card.BackgroundTransparency = 1
    Anim.tween(card, { BackgroundTransparency = 0 }, 0.2)

    return { Close = dismiss, SetTitle = function(_, text) title.Text = tostring(text) end }
end

function NotificationManager:_nextOrder(): number
    self._order = (self._order or 0) + 1
    return self._order
end

Omega._NotificationManager = NotificationManager

-- ============================================================================
-- SECTION 19: DIALOG MANAGER
-- ============================================================================

local DialogManager = {}
DialogManager.__index = DialogManager

function DialogManager.new(window)
    local self = setmetatable({ _window = window }, DialogManager)
    return self
end

local function makeDialog(window, opts, kind)
    opts = opts or {}
    local t = window._theme:GetCurrent()
    local tone = opts.Destructive and t.Error or t.Accent

    local overlay = Util.new("TextButton", { Name = "Dialog", BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1,
        Size = UDim2.fromScale(1, 1), Text = "", AutoButtonColor = false, ZIndex = 300, Parent = window._gui })
    Anim.tween(overlay, { BackgroundTransparency = 0.45 }, 0.18)

    local panel = Util.new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(opts.Width or 360, 0), AutomaticSize = Enum.AutomaticSize.Y,
        BackgroundColor3 = Color3.new(1, 1, 1), Parent = overlay })
    Prim.corner(panel, 12)
    local ps = Prim.stroke(panel, tone, 1); ps.Transparency = 0.45
    Prim.gradient(panel, t.Elevated:Lerp(tone, 0.08), t.Elevated, 90)
    Prim.padding(panel, 18, 18, 16, 18)
    Prim.listLayout(panel, 12)
    local pop = Util.new("UIScale", { Scale = 0.94, Parent = panel })
    Anim.tween(pop, { Scale = 1 }, 0.2, Enum.EasingStyle.Back)

    local head = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 36), LayoutOrder = 1, Parent = panel })
    local tile, tileIcon, tileStroke = Prim.tile(resolveIcon(opts.Icon or (opts.Destructive and "alert-triangle" or (kind == "confirm" and "help-circle" or "info"))) or resolveIcon("info"), 36, head)
    tile.BackgroundColor3 = t.Elevated:Lerp(tone, 0.2); tileStroke.Color = tone; tileIcon.ImageColor3 = tone
    local title = Prim.label(opts.Title or "Are you sure?", 15, Enum.Font.GothamBlack)
    title.Position = UDim2.fromOffset(48, 0); title.Size = UDim2.new(1, -48, 1, 0); title.TextColor3 = t.Text; title.Parent = head

    if opts.Description and opts.Description ~= "" then
        local desc = Prim.label(opts.Description, 12, FONT_BODY)
        desc.Size = UDim2.new(1, 0, 0, 0); desc.AutomaticSize = Enum.AutomaticSize.Y; desc.TextWrapped = true
        desc.TextTruncate = Enum.TextTruncate.None; desc.TextColor3 = t.TextSecondary; desc.LayoutOrder = 2; desc.Parent = panel
    end

    local input
    if opts.Input then
        input = Util.new("TextBox", { Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = t.Secondary, Font = FONT_MEDIUM, TextSize = 12,
            Text = opts.InputDefault or "", PlaceholderText = opts.InputPlaceholder or "", TextColor3 = t.Text,
            PlaceholderColor3 = t.TextMuted, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false, LayoutOrder = 3, Parent = panel })
        Prim.corner(input, 7); Prim.padding(input, 0, 10, 0, 10)
        local is = Prim.stroke(input, t.Accent, 1); is.Transparency = 0.3
    end

    local row = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 34), LayoutOrder = 4, Parent = panel })
    local layout = Prim.listLayout(row, 8, true)
    layout.HorizontalAlignment = Enum.HorizontalAlignment.Right

    local closed = false
    local keyConn
    local function close()
        if closed then return end
        closed = true
        if keyConn then keyConn:Disconnect() end
        Anim.tween(overlay, { BackgroundTransparency = 1 }, 0.12)
        Anim.tween(pop, { Scale = 0.95 }, 0.12)
        task.delay(0.12, function() overlay:Destroy() end)
    end

    local function button(text: string, primary: boolean, order: number, cb)
        local b = Util.new("TextButton", { Size = UDim2.fromOffset(0, 34), AutomaticSize = Enum.AutomaticSize.X, AutoButtonColor = false,
            BackgroundColor3 = Color3.new(1, 1, 1), Font = FONT_BOLD, TextSize = 12, Text = text,
            TextColor3 = primary and t.AccentText or t.Text, LayoutOrder = order, Parent = row })
        Prim.corner(b, 8); Prim.padding(b, 0, 18, 0, 18)
        if primary then
            Prim.gradient(b, tone:Lerp(Color3.new(0, 0, 0), 0.3), tone, 0)
        else
            Prim.gradient(b, t.Component, t.Component, 0)
            Prim.stroke(b, t.Border, 1)
        end
        b.MouseButton1Click:Connect(function() close(); if cb then cb() end end)
        return b
    end

    local function confirm() if opts.OnConfirm then Util.safeCall(opts.OnConfirm, input and input.Text or nil) end end
    local function cancel() if opts.OnCancel then Util.safeCall(opts.OnCancel) end end

    local order = 1
    if opts.CancelText ~= false then button(opts.CancelText or "Cancel", false, order, cancel); order += 1 end
    for _, a in ipairs(opts.Actions or {}) do
        button(a.Name or "Action", false, order, function() if a.Callback then Util.safeCall(a.Callback, input and input.Text or nil) end end)
        order += 1
    end
    button(opts.Confirm or opts.ConfirmText or (kind == "confirm" and "Confirm" or "OK"), true, order, confirm)

    overlay.MouseButton1Click:Connect(function()
        if opts.ClickOutside == false then return end
        local m = Util.pointer()
        local p, s = panel.AbsolutePosition, panel.AbsoluteSize
        if m.X < p.X or m.X > p.X + s.X or m.Y < p.Y or m.Y > p.Y + s.Y then close(); cancel() end
    end)
    keyConn = UserInputService.InputBegan:Connect(function(io)
        if io.KeyCode == Enum.KeyCode.Escape then close(); cancel()
        elseif io.KeyCode == Enum.KeyCode.Return and (not input or not input:IsFocused()) then close(); confirm() end
    end)
    if input then
        input.FocusLost:Connect(function(enter) if enter then close(); confirm() end end)
        task.defer(function() input:CaptureFocus() end)
    end
    return { Close = close }
end

function DialogManager:Confirm(opts) return makeDialog(self._window, opts, "confirm") end
function DialogManager:Modal(opts)   return makeDialog(self._window, opts, "modal") end

Omega._DialogManager = DialogManager

-- ============================================================================
-- SECTION 20: SEARCH MANAGER
-- ============================================================================

local SearchManager = {}
SearchManager.__index = SearchManager

function SearchManager.new(window)
    return setmetatable({
        _window = window,
        _index = {},   -- flat list of { Tab, Subtab, Section, Component, Text }
    }, SearchManager)
end

function SearchManager:Register(entry)
    table.insert(self._index, entry)
end

function SearchManager:Unregister(component)
    for i = #self._index, 1, -1 do
        if self._index[i].Component == component then table.remove(self._index, i) end
    end
end

function SearchManager:Refresh()
    -- Rebuild the searchable text after names or descriptions change.
    for _, e in ipairs(self._index) do
        local c = e.Component
        if c and c._opts then
            local words = { e.Tab and e.Tab._opts.Name or "", c._opts.Name or "", c._opts.Description or "" }
            if c._opts.Keywords then
                for _, w in ipairs(c._opts.Keywords) do table.insert(words, w) end
            end
            e.Text = table.concat(words, " "):lower()
        end
    end
end

function SearchManager:Query(q)
    q = (q or ""):lower()
    if q == "" then return {} end
    local results = {}
    for _, e in ipairs(self._index) do
        local c = e.Component
        local hidden = (c and (c._destroyed or c._visible == false)) or (e.Tab and e.Tab._opts.Visible == false)
        if not hidden and e.Text and e.Text:find(q, 1, true) then
            table.insert(results, e)
            if #results >= 32 then break end
        end
    end
    return results
end

function SearchManager:UnregisterTab(tab)
    for i = #self._index, 1, -1 do
        if self._index[i].Tab == tab then table.remove(self._index, i) end
    end
end

-- Select the tab and subtab, expand the section, scroll the component into
-- view and flash its border.
function SearchManager:JumpTo(entry)
    if not entry then return end
    local window = self._window
    if entry.Tab then entry.Tab:Select() end
    if entry.Subtab then entry.Subtab:Select() end
    if entry.Section and entry.Section._collapsed then entry.Section:Expand() end
    local component = entry.Component
    local root = component and component._root
    if not root then return end
    task.defer(function()
        local page = entry.Section and entry.Section._page
        local scroller = page and page.Scroller
        if scroller then
            local offset = root.AbsolutePosition.Y - scroller.AbsolutePosition.Y + scroller.CanvasPosition.Y - 24
            Anim.tween(scroller, { CanvasPosition = Vector2.new(0, math.max(0, offset)) }, 0.25)
        end
        local stroke = root:FindFirstChildOfClass("UIStroke")
        if not stroke then return end
        local t = window._theme:GetCurrent()
        for _ = 1, 3 do
            Anim.tween(stroke, { Color = t.AccentHover, Thickness = 2 }, 0.12)
            task.wait(0.22)
            Anim.tween(stroke, { Color = t.Border, Thickness = 1 }, 0.18)
            task.wait(0.18)
        end
    end)
end

Omega._SearchManager = SearchManager

-- ============================================================================
-- SECTION 21: PAGES, SECTIONS, TABS, SUBTABS
-- ============================================================================

-- A scrollable page with an adaptive layout: one full-width column until a
-- section asks for the right side, then two equal columns.
local function makePage(parent: Instance)
    local scroller = Prim.scroller()
    scroller.Name = "Page"
    scroller.Size = UDim2.fromScale(1, 1)
    scroller.Parent = parent
    Prim.padding(scroller, 0, 0, 20, 0)

    -- Inset the stack by hand instead of through UIPadding: children sized with
    -- scale ignore padding on a scrolling frame, which used to let the right
    -- column run past the window edge.
    local stack = Util.new("Frame", { Name = "Stack", BackgroundTransparency = 1,
        Position = UDim2.fromOffset(16, 2), Size = UDim2.new(1, -32, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y, Parent = scroller })
    Prim.listLayout(stack, 16)
    local top = Util.new("Frame", { Name = "Top", BackgroundTransparency = 1, Visible = false, LayoutOrder = 1,
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = stack })
    Prim.listLayout(top, 16)
    local cols = Util.new("Frame", { Name = "Columns", BackgroundTransparency = 1, LayoutOrder = 2,
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = stack })
    local left = Util.new("Frame", { Name = "Left", BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Parent = cols })
    local right = Util.new("Frame", { Name = "Right", BackgroundTransparency = 1,
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.fromScale(1, 0),
        Size = UDim2.new(0.5, -7, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Visible = false, Parent = cols })
    Prim.listLayout(left, 16)
    Prim.listLayout(right, 16)

    local page = { Scroller = scroller, Top = top, Left = left, Right = right }
    function page.UseTop() top.Visible = true end
    function page.UseRight()
        if right.Visible then return end
        right.Visible = true
        left.Size = UDim2.new(0.5, -7, 0, 0)
    end
    return page
end

-- ----- Section -----

local Section = {}
Section.__index = Section

function Section.new(parent, opts)
    opts = opts or {}
    local tab = parent._isSubtab and parent._tab or parent
    local window = tab._window
    local theme = window._theme
    local page = parent._page

    local self = setmetatable({
        _window = window, _tab = tab, _subtab = parent._isSubtab and parent or nil, _page = page,
        _opts = opts, _components = {}, _collapsed = false, _destroyed = false,
    }, Section)

    local column = page.Left
    if opts.Side == "Right" then
        page.UseRight()
        column = page.Right
    elseif opts.Side == "Full" then
        page.UseTop()
        column = page.Top
    end

    local root = Util.new("Frame", { Name = "Section_" .. tostring(opts.Name or ""), BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        LayoutOrder = opts.LayoutOrder or (#tab._sections + 1), Parent = column })
    Prim.listLayout(root, 8)

    local header = Util.new("TextButton", { Name = "Header", BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
        Size = UDim2.new(1, 0, 0, 24), LayoutOrder = 1, Parent = root })
    local bar = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, -3),
        Size = UDim2.fromOffset(3, 12), BorderSizePixel = 0, Parent = header })
    Prim.corner(bar, 2)
    local title = Prim.label(string.upper(opts.Name or "Section"), 11, FONT_BOLD)
    title.Position = UDim2.fromOffset(10, 0)
    title.Size = UDim2.new(1, -34, 1, -6)
    title.Parent = header
    local line = Util.new("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.fromScale(0, 1),
        Size = UDim2.new(1, 0, 0, 1), BorderSizePixel = 0, BackgroundColor3 = Color3.new(1, 1, 1), Parent = header })
    local lineGrad = Prim.gradient(line, Color3.new(), Color3.new(), 0)
    lineGrad.Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(1, 0.85) })

    local chevron
    if opts.Collapsible then
        chevron = Prim.image(resolveIcon("chevron-down"), UDim2.fromOffset(14, 14))
        chevron.AnchorPoint = Vector2.new(1, 0.5); chevron.Position = UDim2.new(1, 0, 0.5, -3); chevron.Parent = header
        header.MouseButton1Click:Connect(function() self:ToggleCollapse() end)
    end

    local desc
    if opts.Description then
        desc = Prim.label(opts.Description, 11, FONT_MEDIUM)
        desc.Size = UDim2.new(1, 0, 0, 0); desc.AutomaticSize = Enum.AutomaticSize.Y
        desc.TextWrapped = true; desc.TextTruncate = Enum.TextTruncate.None
        desc.LayoutOrder = 2; desc.Parent = root
    end

    local body = Util.new("Frame", { Name = "Body", BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, LayoutOrder = 3, Parent = root })
    Prim.listLayout(body, 6)

    self._root = root
    self._body = body
    self._header = header
    self._labelInst = title
    self._chev = chevron

    makeThemeable(self, theme, function(t)
        bar.BackgroundColor3 = t.Accent
        title.TextColor3 = t.AccentHover
        Prim.setGradient(lineGrad, t.BorderLight, t.Border)
        if chevron then chevron.ImageColor3 = t.TextMuted end
        if desc then desc.TextColor3 = t.TextMuted end
    end)

    table.insert(tab._sections, self)
    if opts.Collapsed then self:Collapse() end
    return self
end

function Section:_add(component, inst)
    table.insert(self._components, component)
    if inst.LayoutOrder == 0 then inst.LayoutOrder = #self._components end
    inst.Parent = self._body
    local search = self._window._search
    if search then
        local o = component._opts or {}
        search:Register({
            Tab = self._tab, Subtab = self._subtab, Section = self, Component = component,
            Text = table.concat({ self._tab._opts.Name or "", self._opts.Name or "", o.Name or "", o.Description or "",
                o.Tooltip or "", type(o.Keywords) == "table" and table.concat(o.Keywords, " ") or "" }, " "):lower(),
        })
    end
end

function Section:_removeComponent(component)
    for i, c in ipairs(self._components) do
        if c == component then table.remove(self._components, i); break end
    end
    if self._window._search then self._window._search:Unregister(component) end
end

function Section:Collapse()
    self._collapsed = true
    self._body.Visible = false
    if self._chev then Anim.tween(self._chev, { Rotation = -90 }, 0.15) end
end
function Section:Expand()
    self._collapsed = false
    self._body.Visible = true
    if self._chev then Anim.tween(self._chev, { Rotation = 0 }, 0.15) end
end
function Section:ToggleCollapse()
    if self._collapsed then self:Expand() else self:Collapse() end
end
function Section:SetName(name: string)
    self._opts.Name = name
    self._labelInst.Text = string.upper(name)
end
function Section:SetVisible(v: boolean) self._root.Visible = v end
function Section:GetComponents() return table.clone(self._components) end
function Section:Destroy()
    if self._destroyed then return end
    self._destroyed = true
    for i = #self._components, 1, -1 do
        local c = self._components[i]
        if c.Destroy then c:Destroy() end
    end
    if self._themeDisconnect then self._themeDisconnect() end
    self._root:Destroy()
end

local function sectionFactory(name: string)
    return function(self, opts)
        local fn = Components[name]
        if not fn then error("[Omega] Unknown component: " .. name, 2) end
        return fn(self, opts)
    end
end

for method, component in pairs({
    CreateButton = "Button", CreateIconButton = "IconButton",
    CreateToggle = "Toggle", CreateCheckbox = "Checkbox",
    CreateSlider = "Slider", CreateRangeSlider = "RangeSlider",
    CreateDropdown = "Dropdown", CreateMultiDropdown = "MultiDropdown", CreateSearchableDropdown = "SearchableDropdown",
    CreateInput = "TextInput", CreateTextInput = "TextInput", CreateMultilineInput = "MultilineInput", CreateNumberInput = "NumberInput",
    CreateKeybind = "Keybind", CreateColorPicker = "ColorPicker",
    CreateLabel = "Label", CreateParagraph = "Paragraph", CreateDivider = "Divider", CreateSpacer = "Spacer",
    CreateProgressBar = "ProgressBar", CreateBadge = "Badge", CreateStatusIndicator = "StatusIndicator",
    CreateImage = "Image", CreateImageButton = "ImageButton",
    CreateStatCard = "StatCard", CreateStatisticCard = "StatCard",
    CreateLineGraph = "LineGraph", CreateBarGraph = "BarGraph",
    CreateRadio = "Radio", CreateRadioGroup = "Radio", CreateSegmented = "Segmented",
    CreateInfoCard = "InfoCard", CreateTable = "Table", CreateList = "List", CreateSearchableList = "List",
}) do
    (Section :: any)[method] = sectionFactory(component)
end

Omega._Section = Section

-- ----- Tab -----

local Tab = {}
Tab.__index = Tab

function Tab.new(window, opts)
    opts = opts or {}
    local theme = window._theme
    local self = setmetatable({
        _window = window, _opts = opts, _sections = {}, _subtabs = {}, _activeSubtab = nil,
        _destroyed = false, _selected = false, _disabled = opts.Disabled == true,
    }, Tab)

    -- Sidebar entry ---------------------------------------------------------
    local entry = Util.new("TextButton", {
        Name = "Tab_" .. tostring(opts.Name or ""), Size = UDim2.new(1, 0, 0, 38),
        BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 1,
        AutoButtonColor = false, Text = "", Visible = opts.Visible ~= false, Parent = window._tabsList,
    })
    Prim.corner(entry, 8)
    local entryStroke = Prim.stroke(entry, Color3.new(), 1)
    entryStroke.Transparency = 1
    local entryGrad = Prim.gradient(entry, Color3.new(), Color3.new(), 0)
    local indicator = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, 0),
        Size = UDim2.fromOffset(3, 0), BorderSizePixel = 0, Parent = entry })
    Prim.corner(indicator, 2)

    local icon = Prim.image(resolveIcon(opts.Icon) or resolveIcon("circle"), UDim2.fromOffset(17, 17))
    icon.AnchorPoint = Vector2.new(0, 0.5); icon.Position = UDim2.new(0, 13, 0.5, 0); icon.Parent = entry
    local label = Prim.label(opts.Name or "Tab", 13, FONT_BOLD)
    label.Position = UDim2.fromOffset(40, 0); label.Size = UDim2.new(1, -48, 1, 0); label.Parent = entry

    local badge, badgeText
    local function buildBadge()
        if badge then return end
        badge = Util.new("Frame", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0),
            Size = UDim2.fromOffset(0, 18), AutomaticSize = Enum.AutomaticSize.X, Parent = entry })
        Prim.corner(badge, 9)
        Prim.padding(badge, 0, 7, 0, 7)
        badgeText = Prim.label("", 10, FONT_BOLD)
        badgeText.Size = UDim2.fromScale(0, 1); badgeText.AutomaticSize = Enum.AutomaticSize.X
        badgeText.TextTruncate = Enum.TextTruncate.None; badgeText.Parent = badge
    end
    if opts.Badge then buildBadge(); badgeText.Text = tostring(opts.Badge) end

    self._entry = entry
    self._labelInst = label
    self._iconInst = icon

    -- Content page ------------------------------------------------------------
    local container = Util.new("Frame", { Name = "TabPage_" .. tostring(opts.Name or ""), BackgroundTransparency = 1,
        Size = UDim2.fromScale(1, 1), Visible = false, Parent = window._content })
    local head = Util.new("Frame", { Name = "Head", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y, Parent = container })
    Prim.padding(head, 14, 16, 10, 16)
    Prim.listLayout(head, 10)
    local titleBlock = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, opts.Description and 38 or 22), LayoutOrder = 1, Parent = head })
    local pageTitle = Prim.label(opts.Name or "Tab", 18, Enum.Font.GothamBlack)
    pageTitle.Size = UDim2.new(1, 0, 0, 22); pageTitle.Parent = titleBlock
    local pageDesc = Prim.label(opts.Description or "", 12, FONT_MEDIUM)
    pageDesc.Position = UDim2.fromOffset(0, 23); pageDesc.Size = UDim2.new(1, 0, 0, 15)
    pageDesc.Visible = opts.Description ~= nil; pageDesc.Parent = titleBlock

    local subBar = Util.new("Frame", { Name = "Subtabs", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 30),
        Visible = false, LayoutOrder = 2, Parent = head })
    Prim.listLayout(subBar, 6, true)

    local body = Util.new("Frame", { Name = "Body", BackgroundTransparency = 1, Parent = container })
    local function layoutBody()
        local h = head.AbsoluteSize.Y
        body.Position = UDim2.fromOffset(0, h)
        body.Size = UDim2.new(1, 0, 1, -h)
    end
    head:GetPropertyChangedSignal("AbsoluteSize"):Connect(layoutBody)
    layoutBody()

    self._container = container
    self._body = body
    self._subBar = subBar
    self._page = makePage(body)
    self._pageTitle = pageTitle
    self._pageDesc = pageDesc

    local hovered = false
    local function paint()
        local t = theme:GetCurrent()
        local sel = self._selected
        local collapsed = window._sidebarCollapsed
        label.Visible = not collapsed
        icon.Position = collapsed and UDim2.new(0.5, -8, 0.5, 0) or UDim2.new(0, 13, 0.5, 0)
        if badge then badge.Visible = not collapsed end
        if sel then
            entry.BackgroundTransparency = 0
            Prim.setGradient(entryGrad, t.Selected:Lerp(t.Accent, 0.12), t.Sidebar)
            entryStroke.Color = t.Accent
            Anim.tween(entryStroke, { Transparency = 0.45 }, 0.15)
            Anim.tween(indicator, { Size = UDim2.fromOffset(3, 18) }, 0.2, Enum.EasingStyle.Back)
            indicator.BackgroundColor3 = t.AccentHover
            label.TextColor3 = t.Text
            icon.ImageColor3 = t.AccentHover
        else
            entry.BackgroundTransparency = hovered and 0 or 1
            Prim.setGradient(entryGrad, t.Hover, t.Hover)
            Anim.tween(entryStroke, { Transparency = 1 }, 0.15)
            Anim.tween(indicator, { Size = UDim2.fromOffset(3, 0) }, 0.15)
            label.TextColor3 = hovered and t.Text or t.TextSecondary
            icon.ImageColor3 = hovered and t.TextSecondary or t.TextMuted
        end
        label.TextTransparency = self._disabled and 0.6 or 0
        icon.ImageTransparency = self._disabled and 0.6 or 0
        if badge then badge.BackgroundColor3 = t.Accent; badgeText.TextColor3 = t.AccentText end
        pageTitle.TextColor3 = t.Text
        pageDesc.TextColor3 = t.TextMuted
        self._page.Scroller.ScrollBarImageColor3 = t.Scrollbar
        for _, sub in ipairs(self._subtabs) do sub._paint(t) end
    end
    self._paint = paint
    makeThemeable(self, theme, paint)

    self._setBadge = function(text)
        if text == nil or text == "" then
            if badge then badge:Destroy(); badge = nil; badgeText = nil end
            return
        end
        buildBadge()
        badgeText.Text = tostring(text)
        paint()
    end

    entry.MouseEnter:Connect(function() hovered = true; if not self._disabled then paint() end end)
    entry.MouseLeave:Connect(function() hovered = false; paint() end)
    entry.MouseButton1Click:Connect(function() if not self._disabled then self:Select() end end)

    return self
end

function Tab:Select()
    local window = self._window
    if window._activeTab == self then return end
    local previous = window._activeTab
    for _, t in ipairs(window._tabs) do
        if t ~= self and t._selected then t._selected = false; t._container.Visible = false; t._paint() end
    end
    self._selected = true
    window._activeTab = self
    self._container.Visible = true
    self._paint()
    -- Slide the page in slightly for a sense of motion.
    if previous and window._animations then
        self._container.Position = UDim2.fromOffset(0, 8)
        Anim.tween(self._container, { Position = UDim2.fromOffset(0, 0) }, 0.18)
    end
    if self._opts.Callback then Util.safeCall(self._opts.Callback) end
end

function Tab:CreateSection(opts) return Section.new(self, opts) end

function Tab:CreateSubtab(opts)
    opts = opts or {}
    local window = self._window
    local theme = window._theme
    self._subBar.Visible = true
    self._page.Scroller.Visible = false

    local button = Util.new("TextButton", { Name = "Subtab_" .. tostring(opts.Name or ""),
        Size = UDim2.fromOffset(0, 30), AutomaticSize = Enum.AutomaticSize.X,
        BackgroundColor3 = Color3.new(1, 1, 1), AutoButtonColor = false, Text = "",
        LayoutOrder = #self._subtabs + 1, Parent = self._subBar })
    Prim.corner(button, 7)
    Prim.padding(button, 0, 14, 0, opts.Icon and 32 or 14)
    local stroke = Prim.stroke(button, Color3.new(), 1)
    local grad = Prim.gradient(button, Color3.new(), Color3.new(), 0)
    local text = Prim.label(opts.Name or "Subtab", 12, FONT_BOLD)
    text.Size = UDim2.fromScale(0, 1); text.AutomaticSize = Enum.AutomaticSize.X
    text.TextTruncate = Enum.TextTruncate.None; text.Parent = button
    local icon
    if opts.Icon then
        icon = Prim.image(resolveIcon(opts.Icon), UDim2.fromOffset(14, 14))
        icon.AnchorPoint = Vector2.new(0, 0.5); icon.Position = UDim2.new(0, -21, 0.5, 0); icon.Parent = button
    end

    local holder = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Visible = false, Parent = self._body })

    local sub = setmetatable({
        _isSubtab = true, _tab = self, _window = window, _opts = opts, _button = button,
        _holder = holder, _page = makePage(holder), _selected = false,
    }, {})
    local hovered = false
    function sub._paint(t)
        if sub._selected then
            Prim.setGradient(grad, t.AccentDark, t.Accent)
            stroke.Color = t.AccentHover; stroke.Transparency = 0.4
            text.TextColor3 = t.AccentText
            if icon then icon.ImageColor3 = t.AccentText end
        else
            Prim.setGradient(grad, hovered and t.Hover or t.Component, hovered and t.Hover or t.Component)
            stroke.Color = hovered and t.BorderLight or t.Border; stroke.Transparency = 0
            text.TextColor3 = hovered and t.Text or t.TextSecondary
            if icon then icon.ImageColor3 = t.TextMuted end
        end
        sub._page.Scroller.ScrollBarImageColor3 = t.Scrollbar
    end
    function sub:Select()
        for _, other in ipairs(self._tab._subtabs) do
            other._selected = false
            other._holder.Visible = false
            other._paint(theme:GetCurrent())
        end
        self._selected = true
        self._holder.Visible = true
        self._tab._activeSubtab = self
        self._paint(theme:GetCurrent())
        if opts.Callback then Util.safeCall(opts.Callback) end
    end
    function sub:CreateSection(o) return Section.new(sub, o) end
    function sub:SetName(n) opts.Name = n; text.Text = n end
    function sub:SetVisible(v) button.Visible = v end
    function sub:Destroy() button:Destroy(); holder:Destroy() end

    button.MouseEnter:Connect(function() hovered = true; sub._paint(theme:GetCurrent()) end)
    button.MouseLeave:Connect(function() hovered = false; sub._paint(theme:GetCurrent()) end)
    button.MouseButton1Click:Connect(function() sub:Select() end)

    table.insert(self._subtabs, sub)
    sub._paint(theme:GetCurrent())
    if #self._subtabs == 1 then sub:Select() end
    return sub
end

function Tab:GetSubtab(name: string)
    for _, s in ipairs(self._subtabs) do if s._opts.Name == name then return s end end
    return nil
end

function Tab:SetName(name: string)
    self._opts.Name = name
    self._labelInst.Text = name
    self._pageTitle.Text = name
    self._window:_relayoutTabs()
end
function Tab:SetDescription(desc: string?)
    self._opts.Description = desc
    self._pageDesc.Text = desc or ""
    self._pageDesc.Visible = desc ~= nil and desc ~= ""
    self._pageDesc.Parent.Size = UDim2.new(1, 0, 0, self._pageDesc.Visible and 38 or 22)
end
function Tab:SetIcon(i) self._iconInst.Image = resolveIcon(i) or resolveIcon("circle") or "" end
function Tab:SetVisible(v: boolean)
    self._opts.Visible = v
    self._entry.Visible = v
    self._window:_relayoutTabs()
end
function Tab:SetDisabled(v: boolean) self._disabled = v; self._paint() end
function Tab:SetBadge(text)
    self._opts.Badge = text
    self._setBadge(text)
end
function Tab:Destroy()
    if self._destroyed then return end
    self._destroyed = true
    for i = #self._sections, 1, -1 do self._sections[i]:Destroy() end
    if self._themeDisconnect then self._themeDisconnect() end
    self._window._search:UnregisterTab(self)
    if self._homeDisconnect then self._homeDisconnect() end
    self._entry:Destroy()
    self._container:Destroy()
    local window = self._window
    for i, t in ipairs(window._tabs) do if t == self then table.remove(window._tabs, i); break end end
    if window._destroyed then return end
    if window._activeTab == self then
        window._activeTab = nil
        if window._tabs[1] then window._tabs[1]:Select() end
    end
    window:_relayoutTabs()
end

Omega._Tab = Tab

-- ----- Window -----

local Window = {}
Window.__index = Window

local TOPBAR_H = 56
local SIDEBAR_W = 200
local SIDEBAR_COLLAPSED_W = 64
local CARD_H = 64

local function resolveParent(explicit: Instance?): Instance
    if explicit then return explicit end
    local ok, hui = pcall(function() return (gethui :: any)() end)
    if ok and typeof(hui) == "Instance" then return hui end
    local pg = LocalPlayer and LocalPlayer:FindFirstChildOfClass("PlayerGui")
    if pg then return pg end
    return CoreGui
end

function Window.new(opts)
    opts = opts or {}
    local self = setmetatable({
        _opts = opts, _tabs = {}, _tabCounter = 0, _categories = {}, _activeTab = nil,
        _destroyed = false, _visible = true, _minimized = false,
        _sidebarCollapsed = opts.SidebarCollapsed == true,
        _animations = opts.Animations ~= false,
        _userScale = 1, _connections = {},
    }, Window)

    self._theme = Omega._ThemeManager.new()
    if opts.Theme then self._theme:Set(opts.Theme) end
    self._config = Omega._ConfigManager.new({ Adapter = opts.ConfigAdapter, Default = opts.DefaultConfig, AutoSave = opts.AutoSaveConfig })
    self._playerInfo = Omega._PlayerInfo.new()
    self._stats = Omega._StatsProvider.new()
    self._search = Omega._SearchManager.new(self)
    if opts.AnimationSpeed then Anim.DefaultDuration = 0.15 / math.max(0.1, opts.AnimationSpeed) end
    if not self._animations then Anim.DefaultDuration = 0 end

    local function track(conn) table.insert(self._connections, conn); return conn end
    self._track = track

    -- Replace an earlier copy of the same window (re-executed scripts).
    local parent = resolveParent(opts.Parent)
    local guiName = "Omega_" .. tostring(opts.Id or "Main")
    if opts.ReplaceExisting ~= false then
        for _, child in ipairs(parent:GetChildren()) do
            if child:IsA("ScreenGui") and child.Name == guiName then
                local unload = child:FindFirstChild("OmegaUnload")
                if unload and unload:IsA("BindableEvent") then pcall(function() unload:Fire() end) end
                if child.Parent then child:Destroy() end
            end
        end
    end

    local gui = Util.new("ScreenGui", {
        Name = guiName, ResetOnSpawn = false, IgnoreGuiInset = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = opts.DisplayOrder or 100,
    })
    local unloadEvent = Util.new("BindableEvent", { Name = "OmegaUnload", Parent = gui })
    track(unloadEvent.Event:Connect(function() self:Destroy() end))
    self._gui = gui

    -- Size, clamped to the viewport.
    local camera = workspace.CurrentCamera
    local vp = camera and camera.ViewportSize or Vector2.new(1280, 720)
    local want = opts.Size or UDim2.fromOffset(860, 540)
    local minSize = opts.MinSize or Vector2.new(560, 360)
    local maxSize = opts.MaxSize or Vector2.new(1600, 1000)
    local w = math.clamp(want.X.Offset, minSize.X, maxSize.X)
    local h = math.clamp(want.Y.Offset, minSize.Y, maxSize.Y)
    self._defaultSize = Vector2.new(w, h)
    self._minSize, self._maxSize = minSize, maxSize

    -- Holder: dragged and resized. Glow layers sit behind the clipped main frame.
    local holder = Util.new("Frame", { Name = "Window", AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(w, h), BackgroundTransparency = 1, Parent = gui })
    local scale = Util.new("UIScale", { Parent = holder })
    self._holder, self._scale = holder, scale

    local glows = {}
    for i, th in ipairs({ 2, 5, 10 }) do
        local g = Util.new("Frame", { Name = "Glow" .. i, Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ZIndex = 0, Parent = holder })
        Prim.corner(g, 14)
        local s = Prim.stroke(g, Color3.new(), th)
        s.Transparency = 0.72 + i * 0.07
        glows[i] = s
    end

    local main = Util.new("Frame", { Name = "Main", Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
        ClipsDescendants = true, ZIndex = 1, Parent = holder })
    Prim.corner(main, 12)
    local mainGrad = Prim.gradient(main, Color3.new(), Color3.new(), 125)
    local mainStroke = Prim.stroke(main, Color3.new(1, 1, 1), 1)
    local mainStrokeGrad = Prim.gradient(mainStroke, Color3.new(), Color3.new(), 35)
    self._main = main

    -- Top bar -------------------------------------------------------------------
    local topbar = Util.new("Frame", { Name = "TopBar", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, TOPBAR_H), Parent = main })
    local topLine = Util.new("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.fromScale(0, 1),
        Size = UDim2.new(1, 0, 0, 1), BorderSizePixel = 0, BackgroundColor3 = Color3.new(1, 1, 1), Parent = topbar })
    local topLineGrad = Prim.gradient(topLine, Color3.new(), Color3.new(), 0)
    topLineGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.6), NumberSequenceKeypoint.new(0.25, 0), NumberSequenceKeypoint.new(1, 0.6) })

    local logo = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 16, 0.5, 0),
        Size = UDim2.fromOffset(34, 34), BackgroundColor3 = Color3.new(1, 1, 1), Parent = topbar })
    Prim.corner(logo, 9)
    local logoGrad = Prim.gradient(logo, Color3.new(), Color3.new(), 45)
    local logoStroke = Prim.stroke(logo, Color3.new(), 1)
    logoStroke.Transparency = 0.4
    local logoImage = Prim.image(resolveIcon(opts.Logo) or "", UDim2.fromOffset(20, 20))
    logoImage.AnchorPoint = Vector2.new(0.5, 0.5); logoImage.Position = UDim2.fromScale(0.5, 0.5); logoImage.Parent = logo
    local logoGlyph = Prim.label("Ω", 20, Enum.Font.GothamBlack)
    logoGlyph.TextXAlignment = Enum.TextXAlignment.Center; logoGlyph.Size = UDim2.fromScale(1, 1); logoGlyph.Parent = logo
    logoImage.Visible = opts.Logo ~= nil
    logoGlyph.Visible = opts.Logo == nil

    local titleRow = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(60, 10),
        Size = UDim2.new(1, -360, 0, 20), Parent = topbar })
    Prim.listLayout(titleRow, 8, true).VerticalAlignment = Enum.VerticalAlignment.Center
    local titleText = Prim.label(opts.Title or "OMEGA", 15, Enum.Font.GothamBlack)
    titleText.Size = UDim2.fromScale(0, 1); titleText.AutomaticSize = Enum.AutomaticSize.X
    titleText.TextTruncate = Enum.TextTruncate.None; titleText.LayoutOrder = 1; titleText.Parent = titleRow
    local versionPill = Util.new("Frame", { Size = UDim2.fromOffset(0, 18), AutomaticSize = Enum.AutomaticSize.X, LayoutOrder = 2, Parent = titleRow })
    Prim.corner(versionPill, 9)
    Prim.padding(versionPill, 0, 7, 0, 7)
    local versionStroke = Prim.stroke(versionPill, Color3.new(), 1)
    versionStroke.Transparency = 0.5
    local versionText = Prim.label(opts.Version or ("v" .. Omega.Version), 10, FONT_BOLD)
    versionText.Size = UDim2.fromScale(0, 1); versionText.AutomaticSize = Enum.AutomaticSize.X
    versionText.TextTruncate = Enum.TextTruncate.None; versionText.Parent = versionPill
    versionPill.Visible = opts.ShowVersion ~= false

    local subtitle = Prim.label(opts.Subtitle or "", 11, FONT_MEDIUM)
    subtitle.Position = UDim2.fromOffset(60, 31); subtitle.Size = UDim2.new(1, -360, 0, 14); subtitle.Parent = topbar
    if not opts.Subtitle then
        subtitle.Text = self._playerInfo:GetGameName(opts.GameFallback or "Roblox")
        task.delay(2, function()
            if not self._destroyed and not self._opts.Subtitle then
                subtitle.Text = self._playerInfo:GetGameName(opts.GameFallback or "Roblox")
            end
        end)
    end

    local controls = Util.new("Frame", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0),
        Size = UDim2.fromOffset(0, 30), AutomaticSize = Enum.AutomaticSize.X, BackgroundTransparency = 1, Parent = topbar })
    local controlsLayout = Prim.listLayout(controls, 6, true)
    controlsLayout.VerticalAlignment = Enum.VerticalAlignment.Center
    controlsLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right

    local controlButtons = {}
    local function controlButton(iconName: string, order: number, danger: boolean, onClick)
        local b = Util.new("TextButton", { Size = UDim2.fromOffset(30, 30), BackgroundColor3 = Color3.new(1, 1, 1),
            AutoButtonColor = false, Text = "", LayoutOrder = order, Parent = controls })
        Prim.corner(b, 7)
        local s = Prim.stroke(b, Color3.new(), 1)
        local img = Prim.image(resolveIcon(iconName), UDim2.fromOffset(15, 15))
        img.AnchorPoint = Vector2.new(0.5, 0.5); img.Position = UDim2.fromScale(0.5, 0.5); img.Parent = b
        local entry = { Button = b, Stroke = s, Icon = img, Danger = danger, Hover = false }
        table.insert(controlButtons, entry)
        b.MouseEnter:Connect(function()
            entry.Hover = true
            local t = self._theme:GetCurrent()
            Anim.tween(s, { Color = danger and t.Error or t.Accent }, 0.12)
            Anim.tween(img, { ImageColor3 = danger and t.Error or t.Text }, 0.12)
        end)
        b.MouseLeave:Connect(function()
            entry.Hover = false
            local t = self._theme:GetCurrent()
            Anim.tween(s, { Color = t.Border }, 0.15)
            Anim.tween(img, { ImageColor3 = t.TextSecondary }, 0.15)
        end)
        b.MouseButton1Click:Connect(onClick)
        return entry
    end

    -- Global search ---------------------------------------------------------------
    local searchFrame, searchBox
    if opts.Search ~= false then
        searchFrame = Util.new("Frame", { Size = UDim2.fromOffset(210, 30), LayoutOrder = 1, Parent = controls })
        Prim.corner(searchFrame, 8)
        local ss = Prim.stroke(searchFrame, Color3.new(), 1)
        local si = Prim.image(resolveIcon("search"), UDim2.fromOffset(14, 14))
        si.AnchorPoint = Vector2.new(0, 0.5); si.Position = UDim2.new(0, 10, 0.5, 0); si.Parent = searchFrame
        searchBox = Util.new("TextBox", { BackgroundTransparency = 1, Position = UDim2.fromOffset(32, 0),
            Size = UDim2.new(1, -40, 1, 0), Font = FONT_MEDIUM, TextSize = 12, Text = "",
            PlaceholderText = "Search anything…", TextXAlignment = Enum.TextXAlignment.Left,
            ClearTextOnFocus = false, Parent = searchFrame })
        self._searchFrame, self._searchStroke, self._searchIcon, self._searchBox = searchFrame, ss, si, searchBox
    end
    controlButton("minus", 2, false, function() self:Minimize() end)
    controlButton("x", 3, true, function() self:Hide() end)

    -- Sidebar -----------------------------------------------------------------------
    local sw = self._sidebarCollapsed and SIDEBAR_COLLAPSED_W or SIDEBAR_W
    local sidebar = Util.new("Frame", { Name = "Sidebar", Position = UDim2.fromOffset(0, TOPBAR_H),
        Size = UDim2.new(0, sw, 1, -TOPBAR_H), BorderSizePixel = 0, Parent = main })
    -- Only the bottom-left corner is rounded (to follow the window); the fill
    -- strips square off the other three, since clipping ignores UICorner.
    Prim.corner(sidebar, 12)
    local fillTop = Util.new("Frame", { Size = UDim2.new(1, 0, 0, 14), BorderSizePixel = 0, Parent = sidebar })
    local fillRight = Util.new("Frame", { AnchorPoint = Vector2.new(1, 0), Position = UDim2.fromScale(1, 0),
        Size = UDim2.new(0, 14, 1, 0), BorderSizePixel = 0, Parent = sidebar })
    local sideLine = Util.new("Frame", { AnchorPoint = Vector2.new(1, 0), Position = UDim2.fromScale(1, 0),
        Size = UDim2.new(0, 1, 1, 0), BorderSizePixel = 0, ZIndex = 2, Parent = sidebar })

    local tabsScroll = Prim.scroller()
    tabsScroll.Position = UDim2.fromOffset(0, 10)
    tabsScroll.Size = UDim2.new(1, 0, 1, -(10 + CARD_H + 20))
    tabsScroll.Parent = sidebar
    local tabsList = Util.new("Frame", { Name = "Tabs", BackgroundTransparency = 1,
        Position = UDim2.fromOffset(10, 4), Size = UDim2.new(1, -20, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y, Parent = tabsScroll })
    Prim.listLayout(tabsList, 3)
    self._sidebar, self._tabsScroll, self._tabsList = sidebar, tabsScroll, tabsList
    self._sidebarFills = { fillTop, fillRight }

    -- Player card -----------------------------------------------------------------
    local card = Util.new("Frame", { Name = "PlayerCard", AnchorPoint = Vector2.new(0, 1), Position = UDim2.new(0, 10, 1, -10),
        Size = UDim2.new(1, -20, 0, CARD_H), BackgroundColor3 = Color3.new(1, 1, 1), Parent = sidebar })
    Prim.corner(card, 10)
    local cardStroke = Prim.stroke(card, Color3.new(), 1)
    local cardGrad = Prim.gradient(card, Color3.new(), Color3.new(), 0)
    local ring = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 10, 0.5, 0),
        Size = UDim2.fromOffset(42, 42), BackgroundColor3 = Color3.new(1, 1, 1), Parent = card })
    Prim.corner(ring, 21)
    local ringGrad = Prim.gradient(ring, Color3.new(), Color3.new(), 45)
    local avatar = Util.new("ImageLabel", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(37, 37), Image = self._playerInfo:GetThumbnail(), ScaleType = Enum.ScaleType.Crop, Parent = ring })
    Prim.corner(avatar, 19)
    local status = Util.new("Frame", { AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, 1, 1, 1),
        Size = UDim2.fromOffset(12, 12), Parent = ring })
    Prim.corner(status, 6)
    local statusStroke = Prim.stroke(status, Color3.new(), 2)

    local cardText = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(62, 0), Size = UDim2.new(1, -70, 1, 0), Parent = card })
    local nameLabel = Prim.label(self._playerInfo:GetDisplayName(), 13, FONT_BOLD)
    nameLabel.Position = UDim2.fromOffset(0, 11); nameLabel.Size = UDim2.new(1, 0, 0, 15); nameLabel.Parent = cardText
    local userLabel = Prim.label("@" .. self._playerInfo:GetUserName(), 11, FONT_MEDIUM)
    userLabel.Position = UDim2.fromOffset(0, 27); userLabel.Size = UDim2.new(1, 0, 0, 13); userLabel.Parent = cardText
    local ageLabel = Prim.label("account: " .. self._playerInfo:GetAccountAgeText(), 10, FONT_MEDIUM)
    ageLabel.Position = UDim2.fromOffset(0, 41); ageLabel.Size = UDim2.new(1, 0, 0, 12); ageLabel.Parent = cardText
    self._card, self._cardText = card, cardText
    self._titleText, self._subtitle = titleText, subtitle
    self._logoImage, self._logoGlyph = logoImage, logoGlyph

    -- Content ------------------------------------------------------------------------
    local content = Util.new("Frame", { Name = "Content", BackgroundTransparency = 1,
        Position = UDim2.fromOffset(sw, TOPBAR_H), Size = UDim2.new(1, -sw, 1, -TOPBAR_H), ClipsDescendants = true, Parent = main })
    self._content = content

    -- Resize grip (bottom-right corner). A faint chip keeps it findable when
    -- cards scroll underneath it; double-clicking snaps back to the default size.
    local grip = Util.new("TextButton", { AnchorPoint = Vector2.new(1, 1), Position = UDim2.fromScale(1, 1),
        Size = UDim2.fromOffset(26, 26), BackgroundTransparency = 1, Text = "", AutoButtonColor = false, ZIndex = 10, Parent = main })
    local gripChip = Util.new("Frame", { AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -4, 1, -4),
        Size = UDim2.fromOffset(18, 18), BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 0.35, Parent = grip })
    Prim.corner(gripChip, 6)
    local gripStroke = Prim.stroke(gripChip, Color3.new(), 1)
    gripStroke.Transparency = 0.5
    local gripIcon = Prim.image(resolveIcon("maximize-2") or resolveIcon("move"), UDim2.fromOffset(10, 10))
    gripIcon.AnchorPoint = Vector2.new(0.5, 0.5); gripIcon.Position = UDim2.fromScale(0.5, 0.5); gripIcon.Rotation = 90; gripIcon.Parent = gripChip
    local gripHover = false
    grip.MouseEnter:Connect(function()
        gripHover = true
        local t = self._theme:GetCurrent()
        Anim.tween(gripChip, { BackgroundTransparency = 0 }, 0.12)
        Anim.tween(gripStroke, { Color = t.Accent, Transparency = 0 }, 0.12)
        Anim.tween(gripIcon, { ImageColor3 = t.Text }, 0.12)
    end)
    grip.MouseLeave:Connect(function()
        gripHover = false
        local t = self._theme:GetCurrent()
        Anim.tween(gripChip, { BackgroundTransparency = 0.35 }, 0.15)
        Anim.tween(gripStroke, { Color = t.Border, Transparency = 0.5 }, 0.15)
        Anim.tween(gripIcon, { ImageColor3 = t.TextMuted }, 0.15)
    end)

    -- Overlay for popups: unclipped, above the window.
    local overlay = Util.new("Frame", { Name = "Overlay", BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), ZIndex = 50, Parent = gui })
    self._overlay = overlay

    -- Floating reopen button (shown while hidden; essential on touch devices).
    local reopen = Util.new("TextButton", { Name = "Reopen", AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 16, 0.5, 0),
        Size = UDim2.fromOffset(46, 46), BackgroundColor3 = Color3.new(1, 1, 1), AutoButtonColor = false, Text = "",
        Visible = false, ZIndex = 40, Parent = gui })
    Prim.corner(reopen, 23)
    local reopenGrad = Prim.gradient(reopen, Color3.new(), Color3.new(), 45)
    local reopenStroke = Prim.stroke(reopen, Color3.new(), 2)
    reopenStroke.Transparency = 0.5
    local reopenGlyph = logoGlyph:Clone(); reopenGlyph.Parent = reopen
    local reopenImage = logoImage:Clone(); reopenImage.Parent = reopen
    self._reopen = reopen
    self._mobileButton = opts.MobileButton ~= false

    gui.Parent = parent

    -- Managers that need the ScreenGui.
    self._notifs = NotificationManager.new(self)
    self._dialogs = DialogManager.new(self)
    if opts.NotificationPosition then self._notifs:SetPosition(opts.NotificationPosition) end

    -- Theme painting for the chrome -------------------------------------------------
    local function paint(t)
        Prim.setGradient(mainGrad, t.Background:Lerp(t.Accent, t.Light and 0.04 or 0.07), t.Background)
        Prim.setGradient(mainStrokeGrad, t.Accent, t.Border)
        for _, s in ipairs(glows) do s.Color = t.Accent end
        Prim.setGradient(topLineGrad, t.Accent, t.Border)
        Prim.setGradient(logoGrad, t.AccentHover, t.AccentDark)
        logoStroke.Color = t.AccentHover
        logoImage.ImageColor3 = t.AccentText; logoGlyph.TextColor3 = t.AccentText
        titleText.TextColor3 = t.Text
        versionPill.BackgroundColor3 = t.AccentMuted; versionStroke.Color = t.Accent; versionText.TextColor3 = t.AccentHover
        subtitle.TextColor3 = t.TextMuted
        for _, c in ipairs(controlButtons) do
            c.Button.BackgroundColor3 = t.Component
            c.Stroke.Color = c.Hover and (c.Danger and t.Error or t.Accent) or t.Border
            c.Icon.ImageColor3 = c.Hover and (c.Danger and t.Error or t.Text) or t.TextSecondary
        end
        if searchFrame then
            searchFrame.BackgroundColor3 = t.Secondary
            self._searchStroke.Color = searchBox:IsFocused() and t.Accent or t.Border
            self._searchIcon.ImageColor3 = t.TextMuted
            searchBox.TextColor3 = t.Text; searchBox.PlaceholderColor3 = t.TextMuted
        end
        sidebar.BackgroundColor3 = t.Sidebar
        fillTop.BackgroundColor3 = t.Sidebar
        fillRight.BackgroundColor3 = t.Sidebar
        sideLine.BackgroundColor3 = t.Border
        tabsScroll.ScrollBarImageColor3 = t.Scrollbar
        Prim.setGradient(cardGrad, t.Component:Lerp(t.Accent, 0.07), t.Component)
        cardStroke.Color = t.Border
        Prim.setGradient(ringGrad, t.AccentHover, t.AccentDark)
        avatar.BackgroundColor3 = t.Component
        status.BackgroundColor3 = t.Success; statusStroke.Color = t.Component
        nameLabel.TextColor3 = t.Text; userLabel.TextColor3 = t.TextSecondary; ageLabel.TextColor3 = t.TextMuted
        gripChip.BackgroundColor3 = t.Elevated
        gripStroke.Color = gripHover and t.Accent or t.Border
        gripIcon.ImageColor3 = gripHover and t.Text or t.TextMuted
        Prim.setGradient(reopenGrad, t.AccentHover, t.AccentDark)
        reopenStroke.Color = t.AccentHover
        reopenGlyph.TextColor3 = t.AccentText; reopenImage.ImageColor3 = t.AccentText
        for _, cat in pairs(self._categories) do cat.TextColor3 = t.TextMuted end
    end
    self._paintChrome = paint
    self._themeDisconnect = self._theme:OnChanged(paint)
    paint(self._theme:GetCurrent())

    -- Search behaviour ----------------------------------------------------------------
    if searchBox then self:_setupSearch() end

    -- Dragging (top bar) with viewport clamping ------------------------------------------
    local dragging, dragStart, startPos = false, nil, nil
    local function clampToViewport()
        local cam = workspace.CurrentCamera
        if not cam then return end
        local view = cam.ViewportSize
        local size = holder.AbsoluteSize
        local pos = holder.AbsolutePosition
        -- Keep the resize grip reachable: the right and bottom edges stay inside
        -- the viewport, while the left can still tuck most of the way off-screen.
        local nx = math.clamp(pos.X, -size.X + 120, math.max(0, view.X - size.X))
        local ny = math.clamp(pos.Y, 0, math.max(0, view.Y - size.Y))
        if nx ~= pos.X or ny ~= pos.Y then
            holder.Position = UDim2.fromOffset(nx + size.X / 2, ny + size.Y / 2)
        end
    end
    track(topbar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = holder.Position
        end
    end))
    track(UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local d = input.Position - dragStart
            holder.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            if dragging then dragging = false; clampToViewport() end
        end
    end))

    -- Resizing -------------------------------------------------------------------------
    local resizing, rStart, rSize = false, nil, nil
    local lastGripClick = 0
    track(grip.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            local now = os.clock()
            if now - lastGripClick < 0.35 then
                lastGripClick = 0
                Anim.tween(holder, { Size = UDim2.fromOffset(self._defaultSize.X, self._defaultSize.Y) }, 0.2, Enum.EasingStyle.Quint)
                if self._applyScale then self._applyScale() end
                return
            end
            lastGripClick = now
            resizing = true; rStart = input.Position; rSize = holder.Size
        end
    end))
    track(UserInputService.InputChanged:Connect(function(input)
        if not resizing then return end
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            local d = (input.Position - rStart) / math.max(0.1, scale.Scale)
            local nw = math.clamp(rSize.X.Offset + d.X, self._minSize.X, self._maxSize.X)
            local nh = math.clamp(rSize.Y.Offset + d.Y, self._minSize.Y, self._maxSize.Y)
            holder.Size = UDim2.fromOffset(nw, nh)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then resizing = false end
    end))

    -- Automatic scaling for small screens.
    local function applyScale()
        local cam = workspace.CurrentCamera
        local view = cam and cam.ViewportSize or Vector2.new(1280, 720)
        local size = holder.Size
        local fit = math.min(1, (view.X - 24) / math.max(1, size.X.Offset), (view.Y - 24) / math.max(1, size.Y.Offset))
        if opts.AutoScale == false then fit = 1 end
        scale.Scale = math.max(0.4, fit) * self._userScale
    end
    self._applyScale = applyScale
    if camera then track(camera:GetPropertyChangedSignal("ViewportSize"):Connect(applyScale)) end
    applyScale()

    -- Toggle key.
    self._toggleKey = opts.ToggleKey or Enum.KeyCode.RightShift
    track(UserInputService.InputBegan:Connect(function(input, processed)
        if UserInputService:GetFocusedTextBox() then return end
        if self._toggleKey and input.KeyCode == self._toggleKey then self:Toggle() end
    end))
    track(reopen.MouseButton1Click:Connect(function() self:Show() end))

    -- Startup animation.
    if self._animations and opts.StartupAnimation ~= false then
        local pop = Util.new("UIScale", { Scale = 0.94, Parent = main })
        main.BackgroundTransparency = 1
        Anim.tween(main, { BackgroundTransparency = 0 }, 0.3)
        local tw = Anim.tween(pop, { Scale = 1 }, 0.35, Enum.EasingStyle.Back)
        tw.Completed:Once(function() pop:Destroy() end)
    end

    return self
end

-- ----- Search UI -----

function Window:_setupSearch()
    local box = self._searchBox
    local theme = self._theme
    local panel
    local pending

    local function closePanel()
        if panel then panel:Destroy(); panel = nil end
    end

    local function render()
        closePanel()
        local q = box.Text
        if q == "" then return end
        local t = theme:GetCurrent()
        local results = self._search:Query(q)
        local layer = self._overlay
        local frame = self._searchFrame
        local shown = math.min(#results, 8)
        local h = shown == 0 and 44 or (12 + shown * 42)
        local w = 300
        local x = frame.AbsolutePosition.X + frame.AbsoluteSize.X - w - layer.AbsolutePosition.X
        local y = frame.AbsolutePosition.Y + frame.AbsoluteSize.Y + 6 - layer.AbsolutePosition.Y
        panel = Util.new("Frame", { Position = UDim2.fromOffset(math.max(4, x), y), Size = UDim2.fromOffset(w, h),
            BackgroundColor3 = t.Elevated, ZIndex = 210, Parent = layer })
        Prim.corner(panel, 10)
        local ps = Prim.stroke(panel, t.Accent, 1); ps.Transparency = 0.45
        Prim.padding(panel, 6)
        Prim.listLayout(panel, 2)
        if shown == 0 then
            local e = Prim.label("No results for “" .. q .. "”", 12, FONT_MEDIUM)
            e.TextXAlignment = Enum.TextXAlignment.Center; e.Size = UDim2.new(1, 0, 1, 0); e.TextColor3 = t.TextMuted; e.Parent = panel
            return
        end
        for i = 1, shown do
            local r = results[i]
            local c = r.Component
            local isTab = r.IsTab == true
            local item = Util.new("TextButton", { Size = UDim2.new(1, 0, 0, 40), BackgroundColor3 = t.Hover, BackgroundTransparency = 1,
                AutoButtonColor = false, Text = "", LayoutOrder = i, Parent = panel })
            Prim.corner(item, 7)
            local tile, img, ts = Prim.tile(resolveIcon((isTab and r.Tab._opts.Icon) or (c and c._opts and c._opts.Icon) or (r.Tab and r.Tab._opts.Icon)) or resolveIcon("search"), 28, item)
            tile.AnchorPoint = Vector2.new(0, 0.5); tile.Position = UDim2.new(0, 6, 0.5, 0)
            tile.BackgroundColor3 = t.AccentMuted; ts.Color = t.Accent; img.ImageColor3 = t.AccentHover
            local name = Prim.label(isTab and r.Tab._opts.Name or (c and c._opts and c._opts.Name) or "", 12, FONT_BOLD)
            name.Position = UDim2.fromOffset(42, 4); name.Size = UDim2.new(1, -48, 0, 16); name.TextColor3 = t.Text; name.Parent = item
            local pathText = isTab and "Tab" or ((r.Tab and r.Tab._opts.Name or "") .. (r.Subtab and (" › " .. r.Subtab._opts.Name) or "") .. (r.Section and (" › " .. (r.Section._opts.Name or "")) or ""))
            local path = Prim.label(pathText, 10, FONT_MEDIUM)
            path.Position = UDim2.fromOffset(42, 21); path.Size = UDim2.new(1, -48, 0, 13); path.TextColor3 = t.TextMuted; path.Parent = item
            item.MouseEnter:Connect(function() item.BackgroundTransparency = 0 end)
            item.MouseLeave:Connect(function() item.BackgroundTransparency = 1 end)
            item.MouseButton1Click:Connect(function()
                closePanel()
                box.Text = ""
                self._search:JumpTo(r)
            end)
        end
    end

    self._track(box:GetPropertyChangedSignal("Text"):Connect(function()
        if pending then task.cancel(pending) end
        pending = task.delay(0.12, function() pending = nil; if not self._destroyed then render() end end)
    end))
    self._track(box.Focused:Connect(function()
        Anim.tween(self._searchStroke, { Color = theme:GetCurrent().Accent }, 0.12)
        if box.Text ~= "" then render() end
    end))
    self._track(box.FocusLost:Connect(function(enter)
        Anim.tween(self._searchStroke, { Color = theme:GetCurrent().Border }, 0.15)
        if enter then
            local results = self._search:Query(box.Text)
            if results[1] then closePanel(); box.Text = ""; self._search:JumpTo(results[1]); return end
        end
        task.delay(0.15, closePanel)
    end))
    self._searchClose = closePanel
end

-- ----- Tabs & categories -----

function Window:_relayoutTabs()
    local tabs = table.clone(self._tabs)
    local function rank(t)
        if t._isHome then return -math.huge end
        if t._isSettings then return math.huge end
        return t._opts.LayoutOrder or t._order
    end
    table.sort(tabs, function(a, b)
        local ra, rb = rank(a), rank(b)
        if ra == rb then return a._order < b._order end
        return ra < rb
    end)
    self._tabs = tabs

    for _, heading in pairs(self._categories) do heading.Visible = false end
    local order = 0
    local lastCategory = nil
    for _, t in ipairs(tabs) do
        local cat = t._opts.Category
        if cat and cat ~= lastCategory and t._opts.Visible ~= false then
            local heading = self._categories[cat]
            if not heading then
                heading = Prim.label(string.upper(cat), 10, FONT_BOLD)
                heading.Name = "Category_" .. cat
                heading.Size = UDim2.new(1, 0, 0, 26)
                heading.TextYAlignment = Enum.TextYAlignment.Bottom
                Prim.padding(heading, 0, 0, 5, 6)
                heading.TextColor3 = self._theme:GetCurrent().TextMuted
                heading.Parent = self._tabsList
                self._categories[cat] = heading
            end
            order += 1
            heading.LayoutOrder = order
            heading.Visible = not self._sidebarCollapsed
        end
        if t._opts.Visible ~= false then lastCategory = cat end
        order += 1
        t._entry.LayoutOrder = order
    end
end

function Window:CreateTab(opts)
    opts = opts or {}
    self._tabCounter += 1
    local tab = Omega._Tab.new(self, opts)
    tab._order = self._tabCounter
    tab._isHome = opts.__Home == true
    tab._isSettings = opts.__Settings == true
    table.insert(self._tabs, tab)
    self._search:Register({ Tab = tab, IsTab = true, Text = ((opts.Name or "") .. " " .. (opts.Description or "") .. " " .. (opts.Category or "")):lower() })
    self:_relayoutTabs()
    if not self._activeTab or tab._isHome then tab:Select() end
    return tab
end

function Window:GetTab(name: string)
    for _, t in ipairs(self._tabs) do if t._opts.Name == name then return t end end
    return nil
end
function Window:SelectTab(name: string)
    local t = self:GetTab(name)
    if t then t:Select() end
    return t
end
function Window:RemoveTab(tab) if tab then tab:Destroy() end end
function Window:GetTabs() return table.clone(self._tabs) end

-- ----- Visibility, size and appearance -----

function Window:Show()
    if self._destroyed then return end
    self._visible = true
    self._holder.Visible = true
    self._reopen.Visible = false
    if self._animations then
        local pop = Util.new("UIScale", { Scale = 0.96, Parent = self._main })
        Anim.tween(pop, { Scale = 1 }, 0.2, Enum.EasingStyle.Back).Completed:Once(function() pop:Destroy() end)
    end
end
function Window:Hide()
    if self._destroyed then return end
    self._visible = false
    self._holder.Visible = false
    self._reopen.Visible = self._mobileButton
    for _, c in ipairs(self._overlay:GetChildren()) do c:Destroy() end
end
function Window:Toggle() if self._visible then self:Hide() else self:Show() end end
function Window:IsVisible() return self._visible end

function Window:Minimize()
    self._minimized = not self._minimized
    local size = self._holder.Size
    if self._minimized then
        self._restoreHeight = size.Y.Offset
        Anim.tween(self._holder, { Size = UDim2.fromOffset(size.X.Offset, TOPBAR_H) }, 0.25, Enum.EasingStyle.Quint)
    else
        Anim.tween(self._holder, { Size = UDim2.fromOffset(size.X.Offset, self._restoreHeight or self._defaultSize.Y) }, 0.25, Enum.EasingStyle.Quint)
    end
end
function Window:IsMinimized() return self._minimized end

function Window:SetSidebarCollapsed(collapsed: boolean)
    self._sidebarCollapsed = collapsed == true
    local sw = self._sidebarCollapsed and SIDEBAR_COLLAPSED_W or SIDEBAR_W
    Anim.tween(self._sidebar, { Size = UDim2.new(0, sw, 1, -TOPBAR_H) }, 0.22, Enum.EasingStyle.Quint)
    Anim.tween(self._content, { Position = UDim2.fromOffset(sw, TOPBAR_H), Size = UDim2.new(1, -sw, 1, -TOPBAR_H) }, 0.22, Enum.EasingStyle.Quint)
    self._cardText.Visible = not self._sidebarCollapsed
    for _, t in ipairs(self._tabs) do t._paint() end
    for _, h in pairs(self._categories) do h.Visible = false end
    self:_relayoutTabs()
end
function Window:ToggleSidebar() self:SetSidebarCollapsed(not self._sidebarCollapsed) end

function Window:SetPlayerCardVisible(v: boolean)
    self._card.Visible = v
    self._tabsScroll.Size = UDim2.new(1, 0, 1, v and -(10 + CARD_H + 20) or -20)
end
function Window:SetMobileButtonVisible(v: boolean)
    self._mobileButton = v
    if not self._visible then self._reopen.Visible = v end
end

function Window:SetTheme(theme) self._theme:Set(theme) end
function Window:GetTheme() return self._theme:GetCurrentName() end
function Window:SetScale(s: number)
    self._userScale = math.clamp(tonumber(s) or 1, 0.4, 2)
    self._applyScale()
end
function Window:SetTransparency(t: number)
    t = math.clamp(tonumber(t) or 0, 0, 0.9)
    self._main.BackgroundTransparency = t
    self._sidebar.BackgroundTransparency = t
    for _, f in ipairs(self._sidebarFills) do f.BackgroundTransparency = t end
end
function Window:SetToggleKey(key) self._toggleKey = key end
function Window:ResetPosition() self._holder.Position = UDim2.fromScale(0.5, 0.5) end
function Window:ResetSize()
    self._minimized = false
    self._holder.Size = UDim2.fromOffset(self._defaultSize.X, self._defaultSize.Y)
    self._applyScale()
end
function Window:SetTitle(text: string)
    self._opts.Title = text
    self._titleText.Text = text
end
function Window:SetSubtitle(text: string)
    self._opts.Subtitle = text
    self._subtitle.Text = text
end
function Window:SetLogo(logo)
    local id = resolveIcon(logo)
    self._logoImage.Image = id or ""
    self._logoImage.Visible = id ~= nil
    self._logoGlyph.Visible = id == nil
end
function Window:SetAnimations(on: boolean)
    self._animations = on ~= false
    Anim.DefaultDuration = self._animations and 0.15 or 0
end

function Window:Notify(opts)
    opts = opts or {}
    if self._notificationsEnabled == false and not opts.Force then return { Close = function() end } end
    return self._notifs:Notify(opts)
end
function Window:Confirm(opts) return self._dialogs:Confirm(opts) end
function Window:Modal(opts) return self._dialogs:Modal(opts) end
function Window:ThemeManager() return self._theme end
function Window:ConfigManager() return self._config end
function Window:SearchManager() return self._search end
function Window:StatsProvider() return self._stats end
function Window:PlayerInfo() return self._playerInfo end
function Window:GUI() return self._gui end

function Window:Destroy()
    if self._destroyed then return end
    self._destroyed = true
    for _, c in ipairs(self._connections) do pcall(function() c:Disconnect() end) end
    table.clear(self._connections)
    if self._themeDisconnect then self._themeDisconnect() end
    self._stats:Destroy()
    for i = #self._tabs, 1, -1 do pcall(function() self._tabs[i]:Destroy() end) end
    if self._gui then self._gui:Destroy() end
end
function Window:Unload() self:Destroy() end

Omega._Window = Window
-- ============================================================================
-- SECTION 22: PREBUILT HOME PAGE
-- ============================================================================
-- Window options read here (all optional):
--   Discord = { Enabled, Name, Description, Invite, Website }
--   Home = {
--       BannerImage, Hide = { Banner, Stats, Session, Game, Community, ... },
--       Announcements = { { Title, Text, Icon? } },  Changelog = { { Version, Text } },
--       QuickActions = { { Name, Icon, Callback } }, Credits = "...", Support = "...",
--       AppVersion = "1.0.0",
--   }

local function greetingFor(hour: number): string
    if hour < 5 then return "Good evening" end
    if hour < 12 then return "Good morning" end
    if hour < 18 then return "Good afternoon" end
    return "Good evening"
end

-- A Section-like object whose body is any frame, so ordinary components can
-- be placed in grids and custom containers.
local function proxySection(tab, page, body: Instance, name: string)
    return setmetatable({ _window = tab._window, _tab = tab, _page = page, _opts = { Name = name },
        _components = {}, _body = body, _collapsed = false }, Omega._Section)
end

local function pill(parent: Instance, iconName: string?, text: string, order: number)
    local p = Util.new("Frame", { Size = UDim2.fromOffset(0, 22), AutomaticSize = Enum.AutomaticSize.X,
        LayoutOrder = order, BackgroundColor3 = Color3.new(), Parent = parent })
    Prim.corner(p, 11)
    Prim.padding(p, 0, 9, 0, iconName and 25 or 9)
    local s = Prim.stroke(p, Color3.new(), 1)
    local img
    if iconName then
        img = Prim.image(resolveIcon(iconName), UDim2.fromOffset(12, 12))
        img.AnchorPoint = Vector2.new(0, 0.5); img.Position = UDim2.new(0, -17, 0.5, 0); img.Parent = p
    end
    local l = Prim.label(text, 11, FONT_BOLD)
    l.Size = UDim2.fromScale(0, 1); l.AutomaticSize = Enum.AutomaticSize.X; l.TextTruncate = Enum.TextTruncate.None; l.Parent = p
    return { Frame = p, Stroke = s, Icon = img, Label = l }
end

local function createHomeTab(self)
    local o = self._opts.Home or {}
    local hide = o.Hide or {}
    local info = self._playerInfo
    local stats = self._stats
    local theme = self._theme

    local tab = self:CreateTab({ Name = "Home", Icon = "home", Description = "Your session at a glance", __Home = true })
    local page = tab._page
    local painters = {}
    local function onTheme(fn) table.insert(painters, fn) end
    tab.HomeSections = {}

    -- Welcome banner ------------------------------------------------------------
    if not hide.Banner then
        page.UseTop()
        local banner = Util.new("Frame", { Name = "Banner", Size = UDim2.new(1, 0, 0, 124), BackgroundColor3 = Color3.new(1, 1, 1),
            ClipsDescendants = true, LayoutOrder = 1, Parent = page.Top })
        Prim.corner(banner, 12)
        local bStroke = Prim.stroke(banner, Color3.new(), 1)
        local bGrad = Prim.gradient(banner, Color3.new(), Color3.new(), 0)
        if o.BannerImage then
            local img = Util.new("ImageLabel", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Image = resolveIcon(o.BannerImage) or "",
                ImageTransparency = 0.78, ScaleType = Enum.ScaleType.Crop, Parent = banner })
            Prim.corner(img, 12)
        end
        local glyph = Prim.label("Ω", 170, Enum.Font.GothamBlack)
        glyph.AnchorPoint = Vector2.new(1, 0.5); glyph.Position = UDim2.new(1, 30, 0.5, 6); glyph.Size = UDim2.fromOffset(200, 200)
        glyph.TextXAlignment = Enum.TextXAlignment.Center; glyph.TextTransparency = 0.94; glyph.Parent = banner

        local ring = Util.new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 20, 0.5, 0),
            Size = UDim2.fromOffset(76, 76), BackgroundColor3 = Color3.new(1, 1, 1), Parent = banner })
        Prim.corner(ring, 38)
        local ringGrad = Prim.gradient(ring, Color3.new(), Color3.new(), 45)
        local avatar = Util.new("ImageLabel", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
            Size = UDim2.fromOffset(69, 69), Image = info:GetThumbnail(nil, 150), ScaleType = Enum.ScaleType.Crop, Parent = ring })
        Prim.corner(avatar, 35)

        local greet = Prim.label("", 22, Enum.Font.GothamBlack)
        greet.Position = UDim2.fromOffset(112, 26); greet.Size = UDim2.new(1, -290, 0, 28); greet.Parent = banner
        local pills = Util.new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(112, 62),
            Size = UDim2.new(1, -290, 0, 22), Parent = banner })
        Prim.listLayout(pills, 6, true)
        local pUser = pill(pills, "user", "@" .. info:GetUserName(), 1)
        local pGame = pill(pills, "gamepad-2", Util.truncate(info:GetGameName("Roblox"), 34), 2)
        local pAge = pill(pills, "calendar", info:GetAccountAgeText(), 3)

        local clock = Prim.label("", 32, Enum.Font.GothamBlack)
        clock.AnchorPoint = Vector2.new(1, 0); clock.Position = UDim2.new(1, -22, 0, 24); clock.Size = UDim2.fromOffset(160, 36)
        clock.TextXAlignment = Enum.TextXAlignment.Right; clock.Parent = banner
        local date = Prim.label("", 12, FONT_MEDIUM)
        date.AnchorPoint = Vector2.new(1, 0); date.Position = UDim2.new(1, -22, 0, 62); date.Size = UDim2.fromOffset(220, 15)
        date.TextXAlignment = Enum.TextXAlignment.Right; date.Parent = banner
        local session = Prim.label("", 11, FONT_BOLD)
        session.AnchorPoint = Vector2.new(1, 0); session.Position = UDim2.new(1, -22, 0, 80); session.Size = UDim2.fromOffset(220, 14)
        session.TextXAlignment = Enum.TextXAlignment.Right; session.Parent = banner

        local function tick()
            local now = os.date("*t")
            greet.Text = greetingFor(now.hour) .. ", " .. info:GetDisplayName()
            clock.Text = string.format("%02d:%02d", now.hour, now.min)
            date.Text = os.date("%A, %d %B %Y")
            session.Text = "Session " .. Util.formatDuration(info:GetSessionDuration())
            pGame.Label.Text = Util.truncate(info:GetGameName("Roblox"), 34)
        end
        tick()
        task.spawn(function()
            while not self._destroyed and banner.Parent do
                task.wait(1)
                if banner.Parent then tick() end
            end
        end)

        onTheme(function(t)
            Prim.setGradient(bGrad, t.Component:Lerp(t.Accent, t.Light and 0.12 or 0.28), t.Component)
            bStroke.Color = t.Accent; bStroke.Transparency = 0.55
            glyph.TextColor3 = t.AccentHover
            Prim.setGradient(ringGrad, t.AccentHover, t.AccentDark)
            avatar.BackgroundColor3 = t.Component
            greet.TextColor3 = t.Text
            clock.TextColor3 = t.Text
            date.TextColor3 = t.TextSecondary
            session.TextColor3 = t.AccentHover
            for _, p in ipairs({ pUser, pGame, pAge }) do
                p.Frame.BackgroundColor3 = t.Background; p.Frame.BackgroundTransparency = 0.35
                p.Stroke.Color = t.BorderLight; p.Label.TextColor3 = t.TextSecondary
                if p.Icon then p.Icon.ImageColor3 = t.AccentHover end
            end
        end)
        tab.HomeSections.Banner = banner
    end

    -- Live statistics -------------------------------------------------------------------
    if not hide.Stats then
        page.UseTop()
        local grid = Util.new("Frame", { Name = "Stats", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 92), LayoutOrder = 2, Parent = page.Top })
        Prim.gridLayout(grid, UDim2.new(0.25, -9, 0, 92), UDim2.fromOffset(12, 12))

        local function statCard(order: number, label: string, iconName: string, withBars: boolean)
            local card = Util.new("Frame", { BackgroundColor3 = Color3.new(1, 1, 1), LayoutOrder = order, Parent = grid })
            Prim.corner(card, 10)
            local s = Prim.stroke(card, Color3.new(), 1)
            local g = Prim.gradient(card, Color3.new(), Color3.new(), 90)
            Prim.padding(card, 12, 12, 10, 12)
            local name = Prim.label(label, 10, FONT_BOLD); name.Size = UDim2.new(1, -30, 0, 12); name.Parent = card
            local tile, tIcon, tStroke = Prim.tile(resolveIcon(iconName), 24, card)
            tile.AnchorPoint = Vector2.new(1, 0); tile.Position = UDim2.fromScale(1, 0)
            local value = Prim.label("—", 20, Enum.Font.GothamBlack); value.Position = UDim2.fromOffset(0, 18); value.Size = UDim2.new(1, -30, 0, 26); value.Parent = card
            local bars = {}
            local barArea = Util.new("Frame", { BackgroundTransparency = 1, AnchorPoint = Vector2.new(0, 1), Position = UDim2.fromScale(0, 1),
                Size = UDim2.new(1, 0, 0, 18), Parent = card })
            if withBars then
                for i = 1, 24 do
                    local b = Util.new("Frame", { AnchorPoint = Vector2.new(0, 1), Position = UDim2.new((i - 1) / 24, 1, 1, 0),
                        Size = UDim2.new(1 / 24, -2, 0.08, 0), BorderSizePixel = 0, Parent = barArea })
                    Prim.corner(b, 1)
                    bars[i] = b
                end
            else
                local sub = Prim.label("", 11, FONT_MEDIUM); sub.Size = UDim2.fromScale(1, 1); sub.Parent = barArea
                bars.Sub = sub
            end
            local entry = { Value = value, Bars = bars }
            onTheme(function(t)
                Prim.setGradient(g, t.CardTop, t.Component); s.Color = t.Border
                name.TextColor3 = t.TextMuted; value.TextColor3 = t.Text
                tile.BackgroundColor3 = t.AccentMuted; tStroke.Color = t.Accent; tIcon.ImageColor3 = t.AccentHover
                for i, b in ipairs(bars) do b.BackgroundColor3 = t.Accent; b.BackgroundTransparency = i == #bars and 0 or 0.45 end
                if bars.Sub then bars.Sub.TextColor3 = t.TextMuted end
            end)
            return entry
        end

        local fps = statCard(1, "FPS", "activity", true)
        local ping = statCard(2, "PING", "wifi", true)
        local players = statCard(3, "PLAYERS", "users", false)
        local memory = statCard(4, "MEMORY", "cpu", false)

        local function setBars(entry, history)
            local n = #history
            local mx = 1
            for _, v in ipairs(history) do if v and v > mx then mx = v end end
            for i, b in ipairs(entry.Bars) do
                local v = history[n - #entry.Bars + i]
                b.Size = UDim2.new(1 / #entry.Bars, -2, v and math.max(0.08, v / mx) or 0.08, 0)
            end
        end

        stats:OnTick(function(s)
            if self._destroyed then return end
            fps.Value.Text = tostring(math.floor(s:GetFPS() + 0.5))
            setBars(fps, s:GetHistory("fps"))
            local p = s:GetPing()
            ping.Value.Text = p and (math.floor(p + 0.5) .. " ms") or "—"
            setBars(ping, s:GetHistory("ping"))
            players.Value.Text = s:GetPlayerCount() .. " / " .. s:GetMaxPlayers()
            players.Bars.Sub.Text = "in this server"
            local m = s:GetMemory()
            memory.Value.Text = m and (math.floor(m + 0.5) .. " MB") or "—"
            memory.Bars.Sub.Text = m and "client memory" or "unavailable"
        end)
        tab.HomeSections.Stats = grid
    end

    -- Session details (left) --------------------------------------------------------------
    if not hide.Session then
        local sec = tab:CreateSection({ Name = "Session", Side = "Left" })
        local grid = Util.new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 62 * 2 + 10), Parent = sec._body })
        Prim.gridLayout(grid, UDim2.new(0.5, -5, 0, 62), UDim2.fromOffset(10, 10))
        local proxy = proxySection(tab, page, grid, "Session")
        local sessionCard = proxy:CreateStatCard({ Name = "Session time", Value = "0:00", Icon = "clock", Size = UDim2.new() })
        proxy:CreateStatCard({ Name = "Account age", Value = info:GetAccountAgeText():gsub(" old", ""), Icon = "user", Size = UDim2.new() })
        proxy:CreateStatCard({ Name = "Place ID", Value = tostring(info:GetPlaceId()), Icon = "map-pin", Size = UDim2.new() })
        local uptimeCard = proxy:CreateStatCard({ Name = "Server uptime", Value = "—", Icon = "server", Size = UDim2.new() })
        task.spawn(function()
            while not self._destroyed and grid.Parent do
                sessionCard:Set(Util.formatDuration(info:GetSessionDuration()))
                uptimeCard:Set(Util.formatDuration(workspace.DistributedGameTime))
                task.wait(1)
            end
        end)
        tab.HomeSections.Session = sec
    end

    -- Quick actions, announcements, changelog (left) ----------------------------------------
    if o.QuickActions and not hide.QuickActions then
        local sec = tab:CreateSection({ Name = "Quick actions", Side = "Left" })
        for _, a in ipairs(o.QuickActions) do
            sec:CreateButton({ Name = a.Name, Description = a.Description, Icon = a.Icon or "zap", Callback = a.Callback })
        end
        tab.HomeSections.QuickActions = sec
    end
    if o.Announcements and not hide.Announcements then
        local sec = tab:CreateSection({ Name = "Announcements", Side = "Left" })
        for _, a in ipairs(o.Announcements) do
            sec:CreateInfoCard({ Name = a.Title or a.Name, Description = a.Text or a.Description, Icon = a.Icon or "bell", Accent = a.Highlight })
        end
        tab.HomeSections.Announcements = sec
    end
    if o.Changelog and not hide.Changelog then
        local sec = tab:CreateSection({ Name = "Recent updates", Side = "Left", Collapsible = true })
        for _, c in ipairs(o.Changelog) do
            sec:CreateInfoCard({ Name = c.Version or c.Title, Description = c.Text or c.Description, Icon = "git-commit" })
        end
        tab.HomeSections.Changelog = sec
    end

    -- Community (right) -----------------------------------------------------------------------
    local discord = self._opts.Discord or {}
    if discord.Enabled ~= false and not hide.Community then
        local sec = tab:CreateSection({ Name = "Community", Side = "Right" })
        sec:CreateInfoCard({
            Name = discord.Name or "Omega Community",
            Description = discord.Description or "Get help, share setups and hear about updates first.",
            Icon = "message-circle", Accent = true,
        })
        local function link(): string?
            local invite = discord.Invite
            if not invite or invite == "" then return nil end
            if invite:find("discord", 1, true) then return invite end
            return "https://discord.gg/" .. invite
        end
        local function copy(text: string, what: string)
            local ok = pcall(function() (setclipboard :: any)(text) end)
            self:Notify({ Title = ok and (what .. " copied") or what, Description = ok and text or ("Copy this link: " .. text),
                Type = ok and "success" or "info", Duration = ok and 4 or 10 })
        end
        sec:CreateButton({ Name = "Join Discord", Description = link() and "Copies the invite link" or "No invite configured",
            Icon = "external-link", Variant = "accent", Callback = function()
                local l = link()
                if not l then self:Notify({ Title = "Discord", Description = "No invite has been configured.", Type = "warning" }); return end
                if discord.OnJoin then Util.safeCall(discord.OnJoin, l) else copy(l, "Invite") end
            end })
        if discord.Website then
            sec:CreateButton({ Name = "Website", Description = discord.Website, Icon = "globe", Callback = function() copy(discord.Website, "Website") end })
        end
        tab.HomeSections.Community = sec
    end

    -- Game information (right) ----------------------------------------------------------------
    if not hide.Game then
        local sec = tab:CreateSection({ Name = "Game", Side = "Right" })
        local gameName = sec:CreateInfoCard({ Name = info:GetGameName("Roblox"), Description = "Place " .. info:GetPlaceId(), Icon = "gamepad-2" })
        local jobId = game.JobId ~= "" and game.JobId or "Studio session"
        sec:CreateInfoCard({ Name = "Server", Description = jobId, Icon = "server" })
        task.delay(2, function()
            if not self._destroyed and gameName._labelInst then gameName._labelInst.Text = info:GetGameName("Roblox") end
        end)
        tab.HomeSections.Game = sec
    end

    -- Versions, credits, support (right) ----------------------------------------------------------
    if not hide.About then
        local sec = tab:CreateSection({ Name = "About", Side = "Right" })
        local lines = { "Omega " .. Omega.Version }
        if o.AppVersion then table.insert(lines, 1, "Version " .. o.AppVersion) end
        sec:CreateInfoCard({ Name = self._opts.Title or "OMEGA", Description = table.concat(lines, " · "), Icon = "info" })
        if o.Credits then sec:CreateInfoCard({ Name = "Credits", Description = o.Credits, Icon = "award" }) end
        if o.Support then sec:CreateInfoCard({ Name = "Support", Description = o.Support, Icon = "life-buoy" }) end
        tab.HomeSections.About = sec
    end

    local disconnect = theme:OnChanged(function(t) for _, fn in ipairs(painters) do fn(t) end end)
    tab._homeDisconnect = disconnect
    local t = theme:GetCurrent()
    for _, fn in ipairs(painters) do fn(t) end
    return tab
end

Omega._createHomeTab = createHomeTab
-- ============================================================================
-- SECTION 23: PREBUILT SETTINGS PAGE
-- ============================================================================

local THEME_STORE = "__omega_themes"
local PREFS_STORE = "__omega_prefs"

local EDITABLE_COLORS = {
    { Key = "Accent",        Name = "Accent" },
    { Key = "Background",    Name = "Main background" },
    { Key = "Sidebar",       Name = "Sidebar background" },
    { Key = "Component",     Name = "Component background" },
    { Key = "Text",          Name = "Primary text" },
    { Key = "TextSecondary", Name = "Secondary text" },
    { Key = "Border",        Name = "Border" },
}

local function themeToHex(t): {[string]: string}
    local out = {}
    for _, e in ipairs(EDITABLE_COLORS) do out[e.Key] = Util.toHex(t[e.Key]) end
    return out
end

local function themeFromHex(name: string, hex): {[string]: any}?
    if type(hex) ~= "table" then return nil end
    local base = {}
    for _, e in ipairs(EDITABLE_COLORS) do
        local c = Util.fromHex(hex[e.Key] or "")
        if c then base[e.Key] = c end
    end
    if not base.Background or not base.Accent then return nil end
    return base
end

local function createSettingsTab(self)
    local tab = self:CreateTab({ Name = "Settings", Icon = "settings", Description = "Configs, appearance and interface", __Settings = true })
    local cfg = self._config
    local themes = self._theme

    local prefs = cfg:LoadRaw(PREFS_STORE) or {}
    local function savePrefs() cfg:SaveRaw(PREFS_STORE, prefs) end

    local configsSub = tab:CreateSubtab({ Name = "Configs", Icon = "folder" })
    local appearanceSub = tab:CreateSubtab({ Name = "Appearance", Icon = "palette" })
    local interfaceSub = tab:CreateSubtab({ Name = "Interface", Icon = "monitor" })

    -- Configs ---------------------------------------------------------------------------
    local manage = configsSub:CreateSection({ Name = "Configurations", Side = "Left" })
    local nameInput = manage:CreateTextInput({ Name = "Config name", Placeholder = "my-config", Icon = "file-text", MaxLength = 40 })
    local list = manage:CreateDropdown({ Name = "Saved configs", Options = cfg:List(), Icon = "folder-open", Placeholder = "None saved" })

    local function refresh()
        list:SetOptions(cfg:List())
        if cfg:Current() then list:Set(cfg:Current(), true) end
    end
    local function chosen(): string?
        local n = nameInput:Get()
        if type(n) == "string" and n ~= "" then return n end
        return list:Get()
    end
    local function exists(name: string): boolean
        for _, n in ipairs(cfg:List()) do if n == name then return true end end
        return false
    end
    local function report(ok, err, title, name)
        self:Notify({ Title = ok and title or (title .. " failed"), Description = ok and name or tostring(err), Type = ok and "success" or "error" })
    end

    manage:CreateButton({ Name = "Save config", Description = "Create or overwrite", Icon = "save", Variant = "accent", Callback = function()
        local name = chosen()
        if not name or name:sub(1, 2) == "__" then
            self:Notify({ Title = "Config", Description = "Enter a name first.", Type = "warning" }); return
        end
        local function go() local ok, err = cfg:Save(name); refresh(); report(ok, err, "Saved", name) end
        if exists(name) then
            self:Confirm({ Title = "Overwrite config?", Description = "“" .. name .. "” already exists and will be replaced.",
                Confirm = "Overwrite", Destructive = true, Icon = "save", OnConfirm = go })
        else
            go()
        end
    end })
    manage:CreateButton({ Name = "Load config", Icon = "download", Callback = function()
        local name = list:Get() or chosen()
        if not name then self:Notify({ Title = "Config", Description = "Pick a config to load.", Type = "warning" }); return end
        local ok, err = cfg:Load(name)
        report(ok, err, "Loaded", name)
    end })
    manage:CreateButton({ Name = "Rename config", Icon = "edit-2", Callback = function()
        local old = list:Get()
        if not old then self:Notify({ Title = "Config", Description = "Pick a config to rename.", Type = "warning" }); return end
        self:Modal({ Title = "Rename config", Description = "New name for “" .. old .. "”", Icon = "edit-2",
            Input = true, InputDefault = old, Confirm = "Rename", OnConfirm = function(newName)
                if not newName or newName == "" or newName == old then return end
                local ok = cfg:Rename(old, newName)
                refresh()
                report(ok, "could not rename", "Renamed", newName)
            end })
    end })
    manage:CreateButton({ Name = "Delete config", Icon = "trash-2", Variant = "destructive", Callback = function()
        local name = list:Get()
        if not name then self:Notify({ Title = "Config", Description = "Pick a config to delete.", Type = "warning" }); return end
        self:Confirm({ Title = "Delete config?", Description = "“" .. name .. "” will be removed permanently.",
            Confirm = "Delete", Destructive = true, Icon = "trash-2", OnConfirm = function()
                cfg:Delete(name); list:Clear(); refresh()
                self:Notify({ Title = "Deleted", Description = name, Type = "success" })
            end })
    end })
    manage:CreateButton({ Name = "Refresh list", Icon = "refresh-cw", Variant = "secondary", Callback = refresh })

    local auto = configsSub:CreateSection({ Name = "Automation", Side = "Right" })
    auto:CreateButton({ Name = "Set as default", Description = "Loaded automatically next time", Icon = "star", Callback = function()
        local name = list:Get()
        if not name then self:Notify({ Title = "Config", Description = "Pick a config first.", Type = "warning" }); return end
        cfg:SetDefault(name); prefs.Default = name; savePrefs()
        self:Notify({ Title = "Default config", Description = name, Type = "success" })
    end })
    auto:CreateToggle({ Name = "Auto-load default", Icon = "upload", Default = prefs.AutoLoad == true, Callback = function(v)
        prefs.AutoLoad = v; savePrefs()
    end })
    local autoSaveThread
    local autoSave = auto:CreateToggle({ Name = "Auto-save", Description = "Saves the loaded config every 15s", Icon = "clock",
        Default = prefs.AutoSave == true, Callback = function(v)
            prefs.AutoSave = v; savePrefs()
            if autoSaveThread then task.cancel(autoSaveThread); autoSaveThread = nil end
            if v then
                autoSaveThread = task.spawn(function()
                    while not self._destroyed do
                        task.wait(15)
                        local current = cfg:Current()
                        if current then cfg:Save(current) end
                    end
                end)
            end
        end })
    auto:CreateButton({ Name = "Reset to defaults", Description = "Every option returns to its default", Icon = "rotate-ccw", Variant = "destructive",
        Confirm = true, ConfirmTitle = "Reset all options?", ConfirmDescription = "Every component returns to its default value.",
        Callback = function() cfg:ResetAll(); self:Notify({ Title = "Reset", Description = "Default values restored.", Type = "info" }) end })

    local share = configsSub:CreateSection({ Name = "Import / export", Side = "Right" })
    share:CreateButton({ Name = "Export to clipboard", Icon = "clipboard", Callback = function()
        local data = cfg:Export()
        local ok = pcall(function() (setclipboard :: any)(data) end)
        self:Notify({ Title = ok and "Exported" or "Export", Description = ok and "Config JSON copied to clipboard." or "Clipboard is unavailable here.", Type = ok and "success" or "warning" })
    end })
    local importBox = share:CreateMultilineInput({ Name = "Paste config JSON", Placeholder = "{\"_version\":1,\"values\":{…}}" })
    share:CreateButton({ Name = "Import", Icon = "download", Callback = function()
        local ok, err = cfg:Import(importBox:Get() or "")
        report(ok, err, "Imported", "Values applied")
    end })

    -- Appearance --------------------------------------------------------------------------
    local customThemes = cfg:LoadRaw(THEME_STORE) or {}
    for name, hex in pairs(customThemes) do
        local t = themeFromHex(name, hex)
        if t then themes:RegisterCustom(name, t) end
    end
    local function saveThemes() cfg:SaveRaw(THEME_STORE, customThemes) end

    local look = appearanceSub:CreateSection({ Name = "Theme", Side = "Left" })
    local presetDropdown = look:CreateDropdown({ Name = "Theme", Icon = "palette", Options = themes:List(),
        Default = themes:GetCurrentName(), Flag = "__theme", Callback = function(v) if v then themes:Set(v) end end })

    local pickers = {}
    local syncing = false
    for _, e in ipairs(EDITABLE_COLORS) do
        pickers[e.Key] = look:CreateColorPicker({ Name = e.Name, Default = themes:GetCurrent()[e.Key], Flag = "__color_" .. e.Key,
            Callback = function(c)
                if syncing then return end
                if e.Key == "Accent" then
                    local t = themes:GetCurrent()
                    themes:Patch({ Accent = c, AccentHover = c:Lerp(Color3.new(1, 1, 1), 0.22), AccentDark = c:Lerp(Color3.new(0, 0, 0), 0.38),
                        AccentMuted = t.Background:Lerp(c, 0.22), Selected = t.Background:Lerp(c, 0.2) })
                else
                    themes:Patch({ [e.Key] = c })
                end
            end })
    end
    themes:OnChanged(function(t)
        syncing = true
        for key, p in pairs(pickers) do p:Set(t[key], true) end
        syncing = false
    end)

    local editor = appearanceSub:CreateSection({ Name = "Custom themes", Side = "Right" })
    local themeName = editor:CreateTextInput({ Name = "Theme name", Icon = "type", Placeholder = "My theme", MaxLength = 30 })
    editor:CreateButton({ Name = "Save current as theme", Icon = "save", Variant = "accent", Callback = function()
        local name = themeName:Get()
        if not name or name == "" then self:Notify({ Title = "Theme", Description = "Enter a theme name.", Type = "warning" }); return end
        if Omega._Themes[name] then self:Notify({ Title = "Theme", Description = "That name belongs to a built-in theme.", Type = "warning" }); return end
        customThemes[name] = themeToHex(themes:GetCurrent())
        themes:RegisterCustom(name, themeFromHex(name, customThemes[name]))
        saveThemes()
        presetDropdown:SetOptions(themes:List())
        presetDropdown:Set(name, true)
        self:Notify({ Title = "Theme saved", Description = name, Type = "success" })
    end })
    editor:CreateButton({ Name = "Rename theme", Icon = "edit-2", Callback = function()
        local old = presetDropdown:Get()
        if not old or not customThemes[old] then self:Notify({ Title = "Theme", Description = "Select a custom theme first.", Type = "warning" }); return end
        self:Modal({ Title = "Rename theme", Icon = "edit-2", Input = true, InputDefault = old, Confirm = "Rename", OnConfirm = function(n)
            if not n or n == "" or n == old or Omega._Themes[n] then return end
            customThemes[n] = customThemes[old]; customThemes[old] = nil
            themes:RemoveCustom(old); themes:RegisterCustom(n, themeFromHex(n, customThemes[n]))
            saveThemes(); presetDropdown:SetOptions(themes:List()); presetDropdown:Set(n, true); themes:Set(n)
        end })
    end })
    editor:CreateButton({ Name = "Delete theme", Icon = "trash-2", Variant = "destructive", Callback = function()
        local name = presetDropdown:Get()
        if not name or not customThemes[name] then self:Notify({ Title = "Theme", Description = "Select a custom theme first.", Type = "warning" }); return end
        self:Confirm({ Title = "Delete theme?", Description = "“" .. name .. "” will be removed.", Confirm = "Delete", Destructive = true, OnConfirm = function()
            customThemes[name] = nil; themes:RemoveCustom(name); saveThemes()
            themes:Set("Omega"); presetDropdown:SetOptions(themes:List()); presetDropdown:Set("Omega", true)
        end })
    end })
    editor:CreateButton({ Name = "Export theme", Icon = "clipboard", Callback = function()
        local data = HttpService:JSONEncode({ Name = themes:GetCurrentName(), Colors = themeToHex(themes:GetCurrent()) })
        local ok = pcall(function() (setclipboard :: any)(data) end)
        self:Notify({ Title = ok and "Theme copied" or "Export", Description = ok and "Theme JSON copied to clipboard." or data, Type = ok and "success" or "info", Duration = ok and 4 or 12 })
    end })
    local themeImport = editor:CreateTextInput({ Name = "Import theme JSON", Icon = "download", Placeholder = "Paste and press Enter",
        OnEnter = function(text)
            local ok, data = pcall(HttpService.JSONDecode, HttpService, text or "")
            local name = ok and type(data) == "table" and tostring(data.Name or "Imported") or nil
            local base = name and themeFromHex(name, data.Colors)
            if not base then self:Notify({ Title = "Import failed", Description = "That is not a valid Omega theme.", Type = "error" }); return end
            if Omega._Themes[name] then name ..= " (custom)" end
            customThemes[name] = data.Colors
            themes:RegisterCustom(name, base); saveThemes()
            presetDropdown:SetOptions(themes:List()); presetDropdown:Set(name, true); themes:Set(name)
            self:Notify({ Title = "Theme imported", Description = name, Type = "success" })
        end })
    themeImport:SetPlaceholder("Paste and press Enter")
    editor:CreateButton({ Name = "Restore default theme", Icon = "rotate-ccw", Variant = "secondary", Callback = function()
        themes:Set("Omega"); presetDropdown:Set("Omega", true)
    end })

    local motion = appearanceSub:CreateSection({ Name = "Display", Side = "Left" })
    motion:CreateSlider({ Name = "UI scale", Icon = "maximize-2", Min = 0.6, Max = 1.4, Increment = 0.05, Precision = 2, Default = 1,
        Suffix = "x", Flag = "__scale", Callback = function(v) self:SetScale(v) end })
    motion:CreateSlider({ Name = "Transparency", Icon = "droplet", Min = 0, Max = 60, Increment = 5, Default = 0, Suffix = "%",
        Flag = "__transparency", Callback = function(v) self:SetTransparency(v / 100) end })
    local speed = 1
    local animationsOn = true
    local function applyMotion() Anim.DefaultDuration = animationsOn and (0.15 / speed) or 0; self._animations = animationsOn end
    motion:CreateSlider({ Name = "Animation speed", Icon = "clock", Min = 0.5, Max = 2, Increment = 0.1, Precision = 1, Default = 1,
        Suffix = "x", Flag = "__anim_speed", Callback = function(v) speed = v; applyMotion() end })
    motion:CreateToggle({ Name = "Animations", Icon = "layers", Default = true, Flag = "__animations", Callback = function(v) animationsOn = v; applyMotion() end })
    motion:CreateToggle({ Name = "Reduced motion", Description = "Turns off movement but keeps fades", Icon = "eye", Default = false,
        Flag = "__reduced_motion", Callback = function(v) speed = v and 3 or 1; applyMotion() end })

    -- Interface -----------------------------------------------------------------------------
    local win = interfaceSub:CreateSection({ Name = "Window", Side = "Left" })
    win:CreateKeybind({ Name = "Toggle UI", Icon = "command", Default = self._toggleKey, Flag = "__toggle_key",
        Callback = function(k) self:SetToggleKey(k) end })
    win:CreateToggle({ Name = "Collapse sidebar", Description = "Icons only", Icon = "sidebar", Default = self._sidebarCollapsed,
        Flag = "__sidebar_collapsed", Callback = function(v) self:SetSidebarCollapsed(v) end })
    win:CreateToggle({ Name = "Player card", Icon = "user", Default = true, Flag = "__player_card", Callback = function(v) self:SetPlayerCardVisible(v) end })
    win:CreateToggle({ Name = "Mobile reopen button", Icon = "smartphone", Default = true, Flag = "__mobile_button",
        Callback = function(v) self:SetMobileButtonVisible(v) end })
    win:CreateToggle({ Name = "Notifications", Icon = "bell", Default = true, Flag = "__notifications",
        Callback = function(v) self._notificationsEnabled = v end })
    win:CreateToggle({ Name = "Performance stats", Description = "Live stats on the Home page", Icon = "activity", Default = true,
        Flag = "__perf_stats", Callback = function(v)
            local home = self:GetTab("Home")
            local grid = home and home.HomeSections and home.HomeSections.Stats
            if grid then grid.Visible = v end
        end })

    local actions = interfaceSub:CreateSection({ Name = "Actions", Side = "Right" })
    actions:CreateButton({ Name = "Minimize", Icon = "minimize-2", Callback = function() self:Minimize() end })
    actions:CreateButton({ Name = "Reset position", Icon = "move", Callback = function() self:ResetPosition() end })
    actions:CreateButton({ Name = "Reset size", Icon = "maximize-2", Callback = function() self:ResetSize() end })
    actions:CreateButton({ Name = "Restore default settings", Icon = "rotate-ccw", Variant = "secondary",
        Confirm = true, ConfirmTitle = "Restore defaults?", ConfirmDescription = "Every option returns to its default value.",
        Callback = function() cfg:ResetAll(); themes:Set("Omega") end })
    actions:CreateButton({ Name = "Unload Omega", Description = "Removes the interface completely", Icon = "power", Variant = "destructive",
        Callback = function()
            self:Confirm({ Title = "Unload Omega?", Description = "The interface, its connections and its tasks will be removed.",
                Confirm = "Unload", Destructive = true, Icon = "power", OnConfirm = function() self:Destroy() end })
        end })

    -- Startup behaviour ---------------------------------------------------------------------
    if prefs.Default then cfg:SetDefault(prefs.Default) end
    if prefs.AutoSave then autoSave:Set(true, false) end
    if prefs.AutoLoad or self._opts.DefaultConfig then
        task.defer(function()
            if cfg:LoadDefault() then
                refresh()
                self:Notify({ Title = "Config loaded", Description = cfg:GetDefault(), Type = "success" })
            end
        end)
    end
    self._track({ Disconnect = function() if autoSaveThread then task.cancel(autoSaveThread) end end })

    return tab
end

Omega._createSettingsTab = createSettingsTab
-- ============================================================================
-- SECTION 24: PUBLIC API — prebuilt pages
-- ============================================================================

function Window:CreateHomeTab() return Omega._createHomeTab(self) end
function Window:CreateSettingsTab() return Omega._createSettingsTab(self) end

-- ============================================================================
-- SECTION 25: ENTRY — Omega:CreateWindow
-- ============================================================================

function Omega:CreateWindow(opts)
    return Omega._Window.new(opts or {})
end

-- Register a theme for every window created afterwards. Only Background and
-- Accent are required; every other colour is derived.
function Omega:RegisterTheme(name: string, theme: {[string]: any})
    assert(type(name) == "string" and name ~= "", "[Omega] RegisterTheme needs a name")
    assert(type(theme) == "table", "[Omega] RegisterTheme needs a theme table")
    local full = mkTheme(name, theme)
    for k, v in pairs(theme) do full[k] = v end
    Themes[name] = full
end

function Omega:GetVersion() return self.Version end

Omega.Util   = Util
Omega.Themes = Themes
Omega.Icons  = Icons
Omega.Prim   = Prim
Omega.Anim   = Anim

return Omega

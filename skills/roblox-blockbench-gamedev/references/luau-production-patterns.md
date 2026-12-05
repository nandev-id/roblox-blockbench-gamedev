# Luau Production Patterns

These are adaptable templates, not drop-in complete game systems. Verify Roblox API details in the current Studio environment, set ownership and cleanup policies for the experience, and test with multiple clients. Use `--!strict` and modern `task` functions; never use legacy `wait()`, `spawn()`, or `delay()`.

## Tool assembly with WeldConstraint

Place a `Tool` in `StarterPack`, include a `BasePart` named `Handle`, and put the following Script inside the Tool. This attaches every other BasePart under the tool to Handle. For articulated tools, replace the weld with an intentional Motor6D rig.

```lua
--!strict
local tool = script.Parent
assert(tool:IsA("Tool"), "Script must be parented to a Tool")

local handle = tool:FindFirstChild("Handle")
assert(handle and handle:IsA("BasePart"), "Tool requires a BasePart named Handle")

local function assemble(): ()
	for _, descendant in tool:GetDescendants() do
		if descendant:IsA("BasePart") then
			descendant.Anchored = false
			descendant.CanCollide = false
			descendant.Massless = descendant ~= handle
			if descendant ~= handle then
				local existing = descendant:FindFirstChild("ToolHandleWeld")
				if not existing then
					local weld = Instance.new("WeldConstraint")
					weld.Name = "ToolHandleWeld"
					weld.Part0 = handle
					weld.Part1 = descendant
					weld.Parent = descendant
				end
			end
		end
	end
end

assemble()
```

Position parts correctly before creating welds; a `WeldConstraint` preserves the parts' relative transforms at creation. Do not rerun assembly after parts have drifted unless the desired relative transforms are restored.

## Vehicle part assembly

For a rigid chassis, weld visual parts to a designated root part. Leave wheel/suspension parts out of this weld set and connect them using correctly aligned attachments and constraints.

```lua
--!strict
local model = script.Parent
assert(model:IsA("Model"), "Expected a vehicle Model")
local root = model:FindFirstChild("ChassisRoot")
assert(root and root:IsA("BasePart"), "Vehicle needs a BasePart named ChassisRoot")

local function weldRigidVisuals(): ()
	for _, descendant in model:GetDescendants() do
		if descendant:IsA("BasePart") and descendant ~= root and not descendant:GetAttribute("IsConstraintPart") then
			descendant.Anchored = false
			local weld = Instance.new("WeldConstraint")
			weld.Name = "ChassisVisualWeld"
			weld.Part0 = root
			weld.Part1 = descendant
			weld.Parent = descendant
		end
	end
end

weldRigidVisuals()
```

Mark constraint-driven parts explicitly (for example with an `IsConstraintPart` attribute), and configure attachment axes in Studio. Avoid welding a wheel that must rotate.

## RemoteEvent rate limit and validation

Create a `RemoteEvent` in `ReplicatedStorage` named `FireWeapon`. The server derives damage and checks the equipped Tool, character, direction, cadence, and range. Replace the sample ray origin policy and damage values with the game's rules.

```lua
--!strict
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")

local fireEvent = ReplicatedStorage:WaitForChild("FireWeapon") :: RemoteEvent
local lastFireAt: {[Player]: number} = {}
local FIRE_INTERVAL = 0.12
local MAX_RANGE = 500

local function isFiniteVector3(value: any): boolean
	return typeof(value) == "Vector3"
		and value.X == value.X and value.Y == value.Y and value.Z == value.Z
		and math.abs(value.X) < 1e6 and math.abs(value.Y) < 1e6 and math.abs(value.Z) < 1e6
end

fireEvent.OnServerEvent:Connect(function(player: Player, requestedDirection: any)
	if not isFiniteVector3(requestedDirection) or requestedDirection.Magnitude < 0.001 then
		return
	end
	local now = os.clock()
	if now - (lastFireAt[player] or 0) < FIRE_INTERVAL then
		return
	end
	lastFireAt[player] = now

	local character = player.Character
	if not character then return end
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local root = character:FindFirstChild("HumanoidRootPart")	
	if not humanoid or humanoid.Health <= 0 or not root or not root:IsA("BasePart") then return end
	local equippedTool = character:FindFirstChildOfClass("Tool")
	if not equippedTool or equippedTool:GetAttribute("WeaponEnabled") ~= true then return end

	local handle = equippedTool:FindFirstChild("Handle")
	if not handle or not handle:IsA("BasePart") then return end
	local muzzle = equippedTool:FindFirstChild("Muzzle", true)
	local origin = if muzzle and muzzle:IsA("Attachment") then muzzle.WorldPosition else handle.Position
	if (origin - root.Position).Magnitude > 12 then return end

	local direction = requestedDirection.Unit * MAX_RANGE
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {character}
	params.IgnoreWater = true
	local result = Workspace:Raycast(origin, direction, params)
	if result then
		local targetModel = result.Instance:FindFirstAncestorOfClass("Model")
		local targetHumanoid = targetModel and targetModel:FindFirstChildOfClass("Humanoid")
		if targetHumanoid and targetHumanoid.Health > 0 and targetModel ~= character then
			-- Apply server-owned weapon/team/line-of-sight rules here.
			targetHumanoid:TakeDamage(20)
		end
	end
end)

Players.PlayerRemoving:Connect(function(player: Player)
	lastFireAt[player] = nil
end)
```

The sample uses a global per-player cadence. Production games should add per-weapon ammo, team, state, and anti-exploit policy. The client should send aim intent, never a target or claimed damage.

## RemoteFunction request validation

Prefer RemoteEvents for one-way requests. If a RemoteFunction is necessary, validate inputs, rate-limit it, and return a small typed response. Do not yield indefinitely inside `OnServerInvoke`.

```lua
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local request = ReplicatedStorage:WaitForChild("GetPublicLoadout") :: RemoteFunction
local lastRequestAt: {[Player]: number} = {}

request.OnServerInvoke = function(player: Player, slotValue: any): {ok: boolean, itemId: string?}
	if typeof(slotValue) ~= "number" or slotValue % 1 ~= 0 or slotValue < 1 or slotValue > 5 then
		return {ok = false, itemId = nil}
	end
	local now = os.clock()
	if now - (lastRequestAt[player] or 0) < 0.25 then
		return {ok = false, itemId = nil}
	end
	lastRequestAt[player] = now
	-- Read from a server-owned data model; never accept an item ID to grant here.
	return {ok = true, itemId = nil}
end
```

## Tween a hinged door or chest lid

Place this Script under a Model containing a pivoted `Hinge` part and a `ProximityPrompt`. The model pivot must be placed on the hinge axis. For a mesh whose pivot is elsewhere, use a `HingeConstraint` or reposition the model pivot deliberately.

```lua
--!strict
local TweenService = game:GetService("TweenService")
local model = script.Parent
assert(model:IsA("Model"), "Expected a Model")
local prompt = model:FindFirstChildWhichIsA("ProximityPrompt", true)
assert(prompt, "Model needs a ProximityPrompt")

local closedPivot = model:GetPivot()
local openPivot = closedPivot * CFrame.Angles(0, math.rad(90), 0)
local isOpen = false
local busy = false

local function tweenPivot(target: CFrame): ()
	local driver = Instance.new("CFrameValue")
	driver.Value = model:GetPivot()
	local connection = driver:GetPropertyChangedSignal("Value"):Connect(function()
		if model.Parent then model:PivotTo(driver.Value) end
	end)
	local tween = TweenService:Create(driver, TweenInfo.new(0.7, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut), {Value = target})
	tween:Play()
	tween.Completed:Wait()
	connection:Disconnect()
	driver:Destroy()
end

prompt.Triggered:Connect(function(_player: Player)
	if busy or not model.Parent then return end
	busy = true
	isOpen = not isOpen
	prompt.Enabled = false
	tweenPivot(if isOpen then openPivot else closedPivot)
	if prompt.Parent then prompt.Enabled = true end
	busy = false
end)
```

For a true edge hinge, ensure the model pivot is at that hinge; otherwise compute the target pivot around the hinge point or use a constraint. Add server-side access checks and cancellation handling for production.

## Heartbeat wheel/pro-peller rotation

Use a `Motor6D` for a wheel mounted on a character/vehicle rig, or a hinge constraint for physics. This example rotates a visual `BasePart` around its local axis. Set `spinAxis` to the model's actual axle axis and clean up the connection when the model is removed.

```lua
--!strict
local RunService = game:GetService("RunService")
local wheel = script.Parent
assert(wheel:IsA("BasePart"), "Script must be parented to a BasePart")
local radiansPerSecond = math.rad(720)
local spinAxis = Vector3.xAxis

local connection: RBXScriptConnection?
connection = RunService.Heartbeat:Connect(function(deltaTime: number)
	if not wheel.Parent then
		if connection then connection:Disconnect(); connection = nil end
		return
	end
	wheel.CFrame = wheel.CFrame * CFrame.fromAxisAngle(spinAxis, radiansPerSecond * deltaTime)
end)
```

Do not run competing CFrame updates on a physics-owned assembly. Choose either visual animation or constraint simulation and assign network ownership intentionally.

## Small Maid cleanup pattern

This minimal Maid accepts connections, instances, and cleanup functions. Extend it deliberately for the types your project uses; avoid retaining the Maid from long-lived global tables after cleanup.

```lua
--!strict
type CleanupTask = RBXScriptConnection | Instance | (() -> ())
local Maid = {}
Maid.__index = Maid

function Maid.new()
	return setmetatable({tasks = {} :: {CleanupTask}, cleaned = false}, Maid)
end

function Maid:Give<T>(taskValue: T): T
	assert(not self.cleaned, "Cannot add a task to a cleaned Maid")
	table.insert(self.tasks, taskValue :: any)
	return taskValue
end

function Maid:Cleanup(): ()
	if self.cleaned then return end
	self.cleaned = true
	for index = #self.tasks, 1, -1 do
		local taskValue = self.tasks[index]
		if typeof(taskValue) == "RBXScriptConnection" then
			(taskValue :: RBXScriptConnection):Disconnect()
		elseif typeof(taskValue) == "Instance" then
			(taskValue :: Instance):Destroy()
		else
			(taskValue :: () -> ())()
		end
		self.tasks[index] = nil :: any
	end
end

return Maid
```

## Production notes

- Set static scene `BasePart.Anchored = true`. For a Tool, all parts are unanchored and non-collidable and welded to `Handle`; explicitly configure touch/query and mass behavior.
- Disconnect events, cancel/destroy tweens and temporary instances, and clear per-player maps on `PlayerRemoving`.
- Use `task.delay` for delayed work and retain a cancellation/state token when a delayed callback could outlive its target.
- Set collision groups and network ownership explicitly for complex assemblies. Profile actual game behavior instead of imposing a geometry count restriction.

# Upside Engine CommandService

An optional server-authoritative command networking extension for [Upside Engine](https://github.com/notreux/UpsideEngine).

CommandService provides a structured way to send gameplay requests and events between Roblox clients and the server. It includes command registration, payload validation, rate limiting, private client messages, broadcasts, and server-side sanitization.

It works alongside an unmodified Upside Engine installation.

## Purpose

Upside Engine handles 2D objects, scenes, rendering, physics, and object replication. Games still need a way to communicate discrete gameplay actions such as:

- Selecting a character
- Requesting an attack
- Purchasing an item
- Updating preferences
- Starting a round
- Updating quest progress
- Displaying an announcement
- Playing a shared animation or effect

CommandService handles these actions through named commands:

```lua
CommandService:SendServer("SelectCharacter", {
	Character = "Steve",
})
```

The server validates the request, performs the authoritative action, and optionally sends the approved result to one or all clients.

## Features

- Client-to-server commands
- Server-to-client commands
- Server broadcasts
- Registered-command allowlist
- Per-command rate limits
- Burst limits
- Overall per-player traffic limit
- Command-specific validators
- Server-side payload sanitization
- Payload type and size protection
- Protected callbacks
- Unknown-command rejection
- Player cleanup
- Protocol versioning
- One shared RemoteEvent
- Compatible with an unmodified Upside Engine installation

## Installation

Place `UpsideCommandService` beside `UpsideEngine`:

```text
ReplicatedStorage
└── packages
    ├── UpsideEngine
    └── UpsideCommandService
        ├── init.lua
        └── PayloadGuard.lua
```

## Initialization

CommandService must be initialized once on the server and once on each client.

### Server

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local packages = ReplicatedStorage:WaitForChild("packages")
local UpsideEngine = require(
	packages:WaitForChild("UpsideEngine")
)

local CommandService = require(
	packages:WaitForChild("UpsideCommandService")
)

CommandService:Init(UpsideEngine)
```

### Client

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local packages = ReplicatedStorage:WaitForChild("packages")
local UpsideEngine = require(
	packages:WaitForChild("UpsideEngine")
)

local CommandService = require(
	packages:WaitForChild("UpsideCommandService")
)

CommandService:Init(UpsideEngine)
```

`Init()` is safe to call more than once with the same Upside Engine module.

It also returns CommandService, so initialization can be shortened:

```lua
local CommandService = require(
	packages:WaitForChild("UpsideCommandService")
):Init(UpsideEngine)
```

## Registering a server command

Server commands should be registered from `ServerScriptService`.

```lua
CommandService:RegisterServerCommand(
	"SelectCharacter",

	function(player, data)
		player:SetAttribute(
			"SelectedCharacter",
			data.Character
		)

		CommandService:Broadcast(
			"CharacterSelected",
			{
				UserId = player.UserId,
				Character = data.Character,
			}
		)
	end,

	{
		RatePerSecond = 2,
		Burst = 2,

		Validator = function(player, data)
			local allowedCharacters = {
				["Blue Knight"] = true,
				["Red Knight"] = true,
				["Green Knight"] = true,
			}

			if typeof(data) ~= "table"
				or typeof(data.Character) ~= "string"
				or not allowedCharacters[data.Character]
			then
				return false
			end

			return true, {
				Character = data.Character,
			}
		end,
	}
)
```

server processes requests in this order:

```text
Remote request received
→ Overall player rate limit
→ Protocol and command-name checks
→ Payload structure check
→ Registered-command lookup
→ Per-command rate limit
→ Command validator
→ Sanitized payload check
→ Server callback
```

## Sending a command to the server

Clients use `SendServer()`:

```lua
CommandService:SendServer(
	"SelectCharacter",
	{
		Character = "Green Knight",
	}
)
```

The server callback receives:

```lua
function(player, data)
	print(player.Name)
	print(data.Character)
end
```

## Receiving commands on the client

Register a client handler:

```lua
CommandService:RegisterClientCommand(
	"CharacterSelected",

	function(data)
		print(
			data.UserId,
			data.Character
		)

		-- Update local Upside rendering here.
	end
)
```

Client handlers should only control presentation, including:

- Local Upside character rendering
- Interface updates
- Animation playback
- Sound playback
- Visual effects
- Announcements

Important game state must remain authoritative on the server.

## Sending to one client

Use `SendClient()` from the server:

```lua
CommandService:SendClient(
	player,
	"PurchaseResult",
	{
		Success = true,
		NewBalance = 500,
	}
)
```

Only the specified player receives the command.

Good uses include:

- Purchase results
- Personal quest progress
- Inventory updates
- Private errors
- Player-specific interface changes
- Request acknowledgements

## Broadcasting to every client

Use `Broadcast()` from the server:

```lua
CommandService:Broadcast(
	"RoundStarted",
	{
		RoundNumber = 3,
		Duration = 180,
	}
)
```

Every connected client receives the command.

Good uses include:

- Round changes
- Global announcements
- Shared character selections
- Boss spawns
- Match results
- Shared animations
- Scene changes
- Weather changes

Use `SendClient()` when information is private. Use `Broadcast()` when every player needs the result.

## Private response example

### Server

```lua
CommandService:RegisterServerCommand(
	"Echo",

	function(player, data)
		CommandService:SendClient(
			player,
			"EchoResult",
			{
				Text = data.Text,
			}
		)
	end,

	{
		RatePerSecond = 3,
		Burst = 3,

		Validator = function(_player, data)
			if typeof(data) ~= "table"
				or typeof(data.Text) ~= "string"
				or #data.Text > 80
			then
				return false
			end

			return true, {
				Text = data.Text,
			}
		end,
	}
)
```

### Client

```lua
CommandService:RegisterClientCommand(
	"EchoResult",

	function(data)
		print("Server replied:", data.Text)
	end
)

CommandService:SendServer(
	"Echo",
	{
		Text = "Hello from the client",
	}
)
```

## RatePerSecond

`RatePerSecond` controls the sustained number of accepted requests per second for one command and one player.

```lua
RatePerSecond = 5
```

This allows approximately five accepted requests per second.

Extra requests are silently rejected.

Recommended starting points:

```text
Character selection:  2 per second
Purchases:            1 per second
Attacks:              5–10 per second
Movement intentions:  15–30 per second
Preference updates:   2 per second
```

These values must be adjusted for each game.

## Burst

`Burst` controls how many stored requests may be accepted immediately.

```lua
RatePerSecond = 5,
Burst = 2,
```

The player may initially send two immediate requests. Afterward, the allowance refills at five requests per second.

```text
Bucket capacity: 2 requests
Refill speed:    5 requests per second
```

Rate limiting does not prevent replay attacks by itself. It only limits frequency.

Purchases, rewards, and other non-repeatable actions should also use transaction IDs, server state, or monotonic sequence numbers.

## Validators

Validators decide whether a client request is allowed.

Reject a request:

```lua
return false
```

Accept the original payload:

```lua
return true
```

Accept a sanitized replacement payload:

```lua
return true, sanitizedPayload
```

Sanitized payloads are recommended:

```lua
Validator = function(player, data)
	if typeof(data) ~= "table"
		or typeof(data.Volume) ~= "number"
	then
		return false
	end

	return true, {
		Volume = math.clamp(
			data.Volume,
			0,
			1
		),
	}
end
```

Validators should check both payload structure and gameplay permission:

```lua
Validator = function(player, data)
	if not playerOwnsItem(player, data.ItemId) then
		return false
	end

	if not purchaseIsAvailable(data.ItemId) then
		return false
	end

	if playerIsOnPurchaseCooldown(player) then
		return false
	end

	return true, {
		ItemId = data.ItemId,
	}
end
```

## Supported payload values

CommandService supports:

- `nil`
- Booleans
- Finite numbers
- Strings
- Tables
- `Vector2`
- `Vector3`
- `UDim`
- `UDim2`
- `Color3`
- `CFrame`
- `Rect`
- `NumberRange`
- `NumberSequence`
- `ColorSequence`
- `BrickColor`
- `EnumItem`

Tables may contain string or finite-number keys.

## Rejected payload values

PayloadGuard rejects:

- Roblox Instances
- Functions
- Threads
- Unsupported userdata
- `NaN`
- Positive or negative infinity
- Cyclic tables
- Excessively nested tables
- Oversized tables
- Oversized strings
- Unsupported table-key types

Default limits include:

```text
Maximum table depth:       6
Maximum table entries:     128
Maximum individual string: 1,024 characters
Maximum combined strings:  8,192 characters
Maximum command name:      64 characters
```

Valid command names may contain letters, numbers, underscores, periods, and hyphens:

```text
Combat.Attack
Character_Select
Inventory-Purchase
```

## API reference

### `Init`

```lua
CommandService:Init(UpsideEngine)
```

Initializes the transport and client or server event listener.

### `RegisterServerCommand`

```lua
CommandService:RegisterServerCommand(
	name,
	callback,
	options
)
```

Registers a client-to-server command.

Server only.

### `UnregisterServerCommand`

```lua
CommandService:UnregisterServerCommand(name)
```

Removes a server command.

Server only.

### `RegisterClientCommand`

```lua
CommandService:RegisterClientCommand(
	name,
	callback
)
```

Registers a server-to-client handler.

Client only.

### `UnregisterClientCommand`

```lua
CommandService:UnregisterClientCommand(name)
```

Removes a client handler.

Client only.

### `SendServer`

```lua
CommandService:SendServer(name, payload)
```

Sends a command from the client to the server.

Client only.

### `SendClient`

```lua
CommandService:SendClient(
	player,
	name,
	payload
)
```

Sends a command from the server to one client.

Server only.

### `Broadcast`

```lua
CommandService:Broadcast(name, payload)
```

Sends a command from the server to every client.

Server only.

### `GetTransportName`

```lua
print(CommandService:GetTransportName())
```

Returns:

```text
UpsideCommandSocket
```

### `DebugLogging`

```lua
CommandService.DebugLogging = true
```

Enables server warnings for rejected commands and failed callbacks.

This is useful during development but may produce excessive output during deliberate traffic testing.

## Protocol version

Raw packets include a protocol version:

```lua
UpsideCommandSocket:FireServer(
	1,
	commandName,
	payload
)
```

Normal users do not include this manually:

```lua
CommandService:SendServer(
	commandName,
	payload
)
```

CommandService automatically inserts the protocol version.

The version is not a secret or security key. It exists to detect incompatible packet formats.

## Limitations

- CommandService does not hide client-visible source code.
- It does not encrypt RemoteEvent payloads.
- It cannot stop clients from changing their own local rendering.
- It does not automatically understand game-specific permissions.
- It does not replace server-side gameplay validation.
- It does not automatically provide request/response promises.
- It uses one dedicated RemoteEvent because unmodified Upside Engine does not expose custom networking endpoints.

## Relationship with Upside Engine replication

Upside Engine object replication answers:

> What properties changed on this 2D object?

CommandService answers:

> What gameplay action is being requested or what event occurred?

CommandService should be used for actions such as attacks, purchases, selections, quests, announcements, and round state.

Upside Engine replication should be used for synchronized engine objects and properties.

The systems complement each other.

## Credits

Built as an optional extension for [Upside Engine](https://github.com/notreux/UpsideEngine), created by the Upside Engine team.

This project is an independent community extension unless officially adopted by the Upside Engine project.

## License

Apache License 2.0.

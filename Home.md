# Welcome to Placeholder Plugin Wiki!

Welcome to the official wiki for the Placeholder Plugin. This wiki serves as a comprehensive guide to understanding and using the features provided by the Placeholder Plugin for PocketMine-MP servers.

## Overview

The Placeholder Plugin enhances your server's functionality by allowing you to create and use dynamic placeholders. These placeholders can be integrated into various aspects of your server, such as the scoreboard, to display real-time player information.

## Features

- **Dynamic Placeholders:** Easily create custom placeholders using callbacks.
- **Scoreboard Integration:** Seamlessly integrate placeholders into your scoreboard plugin for dynamic player information.
- **Flexible Configuration:** Configure placeholders and their behavior directly through the `config.yml` file.

## Installation

1. Download the latest release from the [releases page](https://github.com/MohamadRZ4/Placeholder/releases).
2. Place the `Placeholder` folder into your PocketMine-MP `plugins` directory.
3. Restart your server to load the plugin.

## Usage

### Creating Custom Placeholders

You can create custom placeholders by implementing the `PlaceholderProvider` interface:

```php
use MohamadRZ\Placeholder\PlaceholderManager;

class ExamplePlaceholder implements PlaceholderProvider {
    
    public function registerPlaceholders(): void {
        PlaceholderManager::addPlaceholder("EXAMPLE", function($player) {
            // Replace with your custom logic to return a string value
            return "Example Placeholder Value";
        });
    }
}
```

### Using Placeholders in Scoreboard

Integrate placeholders into your [scoreboard](https://github.com/MohamadRZ4/Scoreboard) configuration (`config.yml`):

```yaml
scoreboard_lines:
  - "%EXAMPLE%"
```

### Using PlaceholderAPI Methods

#### `replace` Method

The `replace` method allows you to replace placeholders within a given string:

```php
use MohamadRZ\Placeholder\PlaceholderAPI;
use pocketmine\Player;

$player = $event->getPlayer();
$message = "Welcome, %NAME%! You are in world %WORLD% at coordinates (%X%, %Y%, %Z%).";
$replacedMessage = PlaceholderAPI::replace($message, $player);
$player->sendMessage($replacedMessage);
```

#### `get` Method

The `get` method retrieves the value of a specific placeholder:

```php
use MohamadRZ\Placeholder\PlaceholderAPI;

$player = $event->getPlayer();
$worldName = PlaceholderAPI::get("WORLD", ["player" => $player]);
$player->sendMessage("You are currently in world: " . $worldName);
```

## API Documentation

For detailed API usage and available methods, refer to the [API Documentation](https://github.com/MohamadRZ4/Placeholder/wiki).

## Compatibility

- **PocketMine-MP Version:** 1.14 and above
- **API Version:** 3.0.0 and above

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.

## Support

For any questions or issues, please open an [issue](https://github.com/MohamadRZ4/Placeholder/issues) here on GitHub.

# Adding a New Placeholder Expansion to PlaceholderAPI
This guide will show you how to add custom placeholders to your own PocketMine-MP plugin using PlaceholderAPI. You can create your own expansions, register them, and handle placeholder requests based on different parameters. Follow the steps below to integrate new placeholders into your plugin.

## Step 1: Create the Expansion Class
To add a new placeholder, you need to create a new class that extends PlaceholderExpansion. This abstract class ensures that your expansion follows the required structure for identifying, authoring, versioning, and processing placeholder requests.

Here’s an example of how you can create a basic placeholder expansion class:

```php
<?php

namespace YourNamespace\expansion;

use pocketmine\player\Player;
use MohamadRZ4\Placeholder\expansion\PlaceholderExpansion;

class CustomExpansion extends PlaceholderExpansion
{
    public function getIdentifier(): string
    {
        return "custom"; // Unique identifier for your expansion
    }

    public function getAuthor(): string
    {
        return "YourName"; // Your name or the author of the expansion
    }

    public function getVersion(): string
    {
        return "1.0.0"; // Version of your expansion
    }

    public function onPlaceholderRequest(?Player $player, string $params): ?string
    {
        // Define your placeholder logic here
        switch ($params) {
            case "custom_placeholder":
                return "This is a custom placeholder!";
            // Add more cases for other placeholders
            default:
                return null;
        }
    }
}
```
### Explanation of the Code:
getIdentifier(): Returns a unique identifier for your placeholder expansion (e.g., "custom").
getAuthor(): Returns the name of the author of this expansion.
getVersion(): Specifies the version of the expansion.
onPlaceholderRequest(): This method handles the placeholder request logic. Based on the $params (the placeholder request), it returns the appropriate data. In the example, if a player requests the custom_placeholder, it returns the string "This is a custom placeholder!".
## Step 2: Register Your Expansion
After creating your expansion class, you need to register it within your plugin so that PlaceholderAPI knows about it.

In your plugin's onEnable() method, add the following code to register the expansion:

```php
<?php

namespace YourNamespace;

use pocketmine\plugin\PluginBase;
use MohamadRZ4\Placeholder\expansion\PlaceholderAPI;
use YourNamespace\expansion\CustomExpansion;

class YourPlugin extends PluginBase
{
    public function onEnable(): void
    {
        // Register your custom expansion
        PlaceholderAPI::getInstance()->registerExpansion(new CustomExpansion());
    }
}
```
In this example, CustomExpansion is the class you created earlier, and it’s being registered using PlaceholderAPI::getInstance()->registerExpansion().

## Step 3: Using Your Placeholders
Once you’ve registered your expansion, you can start using your custom placeholders in messages, commands, or any part of your plugin. For example, if your placeholder is custom_placeholder, you can use it as follows:

```php
$text = "%online_players%/%max_players%";
$processedText = PlaceholderAPI::getInstance()->processPlaceholders($player, $text);
$this->getLogger()->info(processedText); // Output: 5/100 (Example output)
```
In this example, the placeholder %custom_placeholder% will be replaced with the text "This is a custom placeholder!" when processed.

## Step 4: Handling Multiple Placeholders
You can create multiple custom placeholders in a single expansion class by adding more case statements in the onPlaceholderRequest() method. For example:

```php
public function onPlaceholderRequest(?Player $player, string $params): ?string
{
    switch ($params) {
        case "player_name":
            return $player ? $player->getName() : null;
        case "player_health":
            return $player ? (string)$player->getHealth() : null;
        case "random_number":
            return (string)mt_rand(1, 100); // Random number placeholder
        default:
            return null;
    }
}
```
This way, you can manage multiple placeholders in one class, allowing you to easily create a complex set of placeholders.

## Step 5: Testing Your Placeholders
To test your custom placeholders, you can log messages to the console or show them to players in the game to ensure that they are being replaced correctly. For example:

```php
Copy code
$processedText = PlaceholderAPI::getInstance()->processPlaceholders($player, "%player_name%");
$this->getLogger()->info("Player name: " . $processedText); // Should output the player's name
```
# Conclusion
By following these steps, you can easily add custom placeholders to your PocketMine-MP plugin using PlaceholderAPI. This allows you to create dynamic content for your server and improve the player experience. If you want to add more complex functionality or need advanced features, you can extend the PlaceholderExpansion class further.
# PlaceholderHandler Methods: get, exist, and unregister
In this section, we will explain the three important methods in the PlaceholderHandler class: get, exist, and unregister. These methods are used for managing and handling placeholders in your plugin.

## 1. get Method
### Definition

```php
public function get(string $placeholder): ?string
```
Purpose: The get method retrieves the value associated with a specific placeholder. If the placeholder exists in the $placeholders array, it will return the value of that placeholder. If the placeholder does not exist, it will return null.

### Parameters

- $placeholder: A string representing the placeholder key you want to retrieve. For example, if you want to get the value for %player_name%, you would pass the string "player_name".
### Returns

- The value of the placeholder as a string if it exists.
- null if the placeholder does not exist in the $placeholders array.
### Example Usage

```php
$placeholderHandler = new PlaceholderHandler($configManager, $cacheManager);

// Retrieving the value for a specific placeholder
$playerName = $placeholderHandler->get("player_name");
echo $playerName; // Outputs the value of the placeholder if it exists
```
## 2. exist Method
### Definition

```php
public function exist(string $placeholder): bool
```
Purpose: The exist method checks whether a specific placeholder is present in the $placeholders array. It returns a boolean value: true if the placeholder exists, and false if it does not.

### Parameters

- $placeholder: A string representing the placeholder key you want to check. For example, "player_health".
### Returns

- true if the placeholder exists in the $placeholders array.
- false if the placeholder does not exist.
### Example Usage

```php
$placeholderHandler = new PlaceholderHandler($configManager, $cacheManager);

// Check if the "player_name" placeholder exists
if ($placeholderHandler->exist("player_name")) {
    echo "Placeholder exists!";
} else {
    echo "Placeholder does not exist!";
}
```
### 3. unregister Method
## Definition

```php
public function unregister(string $placeholder): void
```
Purpose: The unregister method removes a placeholder from the $placeholders array. This is useful when you want to clear a specific placeholder that is no longer needed or should not be processed anymore.

### Parameters

- $placeholder: A string representing the placeholder key you want to unregister. For example, "player_ping".
### Returns

- This method does not return any value (void).
### Example Usage

```php
$placeholderHandler = new PlaceholderHandler($configManager, $cacheManager);

// Unregister the "player_health" placeholder
$placeholderHandler->unregister("player_health");

// Check if it was successfully unregistered
if (!$placeholderHandler->exist("player_health")) {
    echo "Placeholder was successfully unregistered.";
}
```

## 1. getPluginAuthor Method
This method returns the author of the plugin.

```php
public function getPluginAuthor(): string
{
    return "MohamadRZ4"; // Replace with your actual plugin author name
}
```
## 2. getPluginVersion Method
This method retrieves the version of the plugin.

```php
public function getPluginVersion(): string
{
    return "1.0.0"; // Replace with the actual version of your plugin
}
```
## 3. getPluginName Method
This method returns the name of the plugin.

```php
public function getPluginName(): string
{
    return "PlaceholderAPI"; // Replace with your plugin's name
}
```
# Summary
- get(): Retrieves the value of a placeholder if it exists.
- exist(): Checks whether a placeholder exists in the list.
- unregister(): Removes a placeholder from the list.

These methods provide a simple and effective way to manage the placeholders used in your plugin. By using them, you can retrieve, check, and remove placeholders as needed, which helps keep the system flexible and dynamic.
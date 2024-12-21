### GeneralExpansion: Placeholder Descriptions

In this section, we'll create a documentation for the placeholders included in the `GeneralExpansion` class. This will include a list of placeholders with descriptions and what each one does.

---

### **Placeholder List and Descriptions**

#### 1. **%online_players%**
- **Description:** Returns the number of currently online players on the server.
- **Example:** If there are 5 players online, this placeholder will return `5`.

#### 2. **%max_players%**
- **Description:** Returns the maximum number of players that can join the server.
- **Example:** If the server's max player limit is 100, this placeholder will return `100`.

#### 3. **%server_motd%**
- **Description:** Returns the server's Message of the Day (MOTD) as configured in the server settings.
- **Example:** If the MOTD is "Welcome to the server!", this placeholder will return `Welcome to the server!`.

#### 4. **%server_version%**
- **Description:** Returns the version of the Minecraft server.
- **Example:** If the server is running on version `1.18.2`, this placeholder will return `1.18.2`.

#### 5. **%server_ip%**
- **Description:** Returns the IP address of the server.
- **Example:** If the server's IP address is `192.168.1.1`, this placeholder will return `192.168.1.1`.

#### 6. **%server_port%**
- **Description:** Returns the port number that the server is running on.
- **Example:** If the server is running on port `19132`, this placeholder will return `19132`.

#### 7. **%player_name%**
- **Description:** Returns the name of the player who is executing the placeholder.
- **Example:** If the player’s name is `Steve`, this placeholder will return `Steve`.

#### 8. **%player_display_name%**
- **Description:** Returns the display name of the player, which could be different from the player's actual name (if they have a nickname or custom display name).
- **Example:** If the player's display name is `SuperSteve`, this placeholder will return `SuperSteve`.

#### 9. **%player_ping%**
- **Description:** Returns the player's ping (latency) to the server.
- **Example:** If the player has a ping of `50` ms, this placeholder will return `50`.

#### 10. **%player_ip%**
- **Description:** Returns the player's IP address.
- **Example:** If the player’s IP address is `192.168.1.100`, this placeholder will return `192.168.1.100`.

#### 11. **%player_health%**
- **Description:** Returns the player's current health.
- **Example:** If the player has 15 health points (out of 20), this placeholder will return `15`.

#### 12. **%player_max_health%**
- **Description:** Returns the player's maximum health.
- **Example:** If the player’s maximum health is 20, this placeholder will return `20`.

#### 13. **%player_x%**
- **Description:** Returns the player's X coordinate in the world.
- **Example:** If the player is at X = 100, this placeholder will return `100`.

#### 14. **%player_y%**
- **Description:** Returns the player's Y coordinate in the world.
- **Example:** If the player is at Y = 65, this placeholder will return `65`.

#### 15. **%player_z%**
- **Description:** Returns the player's Z coordinate in the world.
- **Example:** If the player is at Z = 150, this placeholder will return `150`.

#### 16. **%player_world%**
- **Description:** Returns the display name of the world the player is currently in.
- **Example:** If the player is in the world `world_nether`, this placeholder will return `world_nether`.

#### 17. **%server_time%**
- **Description:** Returns the current server time in the format `HH:MM:SS`.
- **Example:** If the current time is `15:30:45`, this placeholder will return `15:30:45`.

#### 18. **%server_date%**
- **Description:** Returns the current server date in the format `YYYY-MM-DD`.
- **Example:** If today’s date is `2024-12-21`, this placeholder will return `2024-12-21`.

#### 19. **%random_number%**
- **Description:** Returns a random number between 1 and 100.
- **Example:** This could return any number in the range `1` to `100` (e.g., `57`).

#### 20. **%total_worlds%**
- **Description:** Returns the total number of worlds currently loaded in the server.
- **Example:** If there are 3 worlds, this placeholder will return `3`.

#### 21. **%tps%**
- **Description:** Returns the current ticks per second (TPS) of the server, rounded to two decimal places.
- **Example:** If the TPS is `19.8`, this placeholder will return `19.8`.

#### 22. **%uptime%**
- **Description:** Returns the server's uptime in seconds since it was last started.
- **Example:** If the server has been running for 3600 seconds, this placeholder will return `3600 seconds`.

---

### Summary of `GeneralExpansion` Class

- **`GeneralExpansion`** is a class that provides various placeholders for the server's general information, such as player stats, server details, and time.
- The placeholders allow dynamic data to be inserted into messages, helping to provide real-time information about the server or the player.
- **Supported Placeholders:** Server details like MOTD, version, IP, and player statistics like health, coordinates, and ping.

This class can be used within the plugin to replace placeholders with real values, such as displaying the server's current time, the number of online players, or a player’s health. It adds a layer of dynamism and customization to in-game messages, commands, and other features within the plugin.
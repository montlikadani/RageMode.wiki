## How do I set up the database?
Current databases:
- YAML
- MySQL

### YML database
**How do I configure to save the data in a YML file?**
1. Find the option called `statistics` in the RageMode config.yml file and write it to `yaml` (this is the default value).
2. Reload the plugin with the `/rm reload` command. If done, the plugin generates a file that will save the data later.

**Questions and answers when using the YAML database**
- Can I change anything in this file?
  - Yes, it can, but only the values, because if you change anything else, there may be an error.
- What if I changed an item I shouldn't have?
  - As a plugin developer, I am not responsible for the loss of data by other players. (If an error occurs, report it)

### MySQL databse
**How do I configure to save the data to MySQL database?**
1. If you have done the MySQL-related tasks, you need to configure, just change the string called `statistics` in the RageMode config.yml file and enter the word `mysql`.
2. You can find the MySQL connection in the config.yml file (username, password etc..).
3. To set up a MySQL connection with the plugin, you must restart the server (not plugin disable and enable) When done, the plugin has made a connection to the database, but there is nothing in it yet. The table is created for the plugin when someone has played the game at least 1 round.

**Questions and answers when using the YAML database**
- Can I change anything in this database?
  - Not tested, but it is not recommended to change it because it is possible that the server may throw a bug.
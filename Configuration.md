PlaceholderAPI comes with a configuration file that allows you to enable/disable the preloaded placeholders.
```
expansions {
    player = true
    server {
        enabled = true
    }
    sound = false
    rank = false
    economy = false
    javascript = false
    time {
        enabled = false
        format = "uuuu MMM dd HH:mm:ss"
    }
    statistic {
        enabled = true
    }
}
```
If you want to enable a placeholder, simply change the value to true. Certain placeholders also have custom configuration that they might use. For example, time has a `format` value that formats how the time output looks. There is a full description on how to format date and time **[here](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)**.
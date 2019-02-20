All command line parameters are declared in [settings.cpp](https://github.com/procxx/kepka/blob/4fd2f16142bf28d65164fae2dfabd7acaf662403/Telegram/SourceFiles/settings.cpp).

```{ "-testmode"   , KeyFormat::NoValues },
    { "-debug"      , KeyFormat::NoValues },
    { "-many"       , KeyFormat::NoValues },
    { "-key"        , KeyFormat::OneValue },
    { "-autostart"  , KeyFormat::NoValues },
    { "-fixprevious", KeyFormat::NoValues },
    { "-cleanup"    , KeyFormat::NoValues },
    { "-noupdate"   , KeyFormat::NoValues },
    { "-tosettings" , KeyFormat::NoValues },
    { "-startintray", KeyFormat::NoValues },
    { "-sendpath"   , KeyFormat::AllLeftValues },
    { "-workdir"    , KeyFormat::OneValue },
    { "--"          , KeyFormat::OneValue },
```

See [upstream wiki](https://github.com/telegramdesktop/tdesktop/wiki/Command-Line-Switches) for detailed reference.
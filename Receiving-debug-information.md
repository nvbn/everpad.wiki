For creating good bug reports you need debug information.

First of all open you terminal and kill already runned instances of everpad:
```bash
killall everpad everpad-provider everpad-lens
```

Start provider in verbose mode:
```bash
everpad-provider --verbose
```

Open another terminal window and open everpad:
```bash
everpad
```

And output in terminal windows is debug information, attach it to your bug reports.
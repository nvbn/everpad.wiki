Firstly you need to have read and understood the [api specification](https://github.com/nvbn/everpad/wiki/api-specification).

All DE specific items should be added to _everpad/specific/DENAME_, as example for unity is _everpad/specific/unity_. Everpad support launchers and executable services as extensions.

## Launchers
1. Create _launcher.py_ in _everpad/specific/DENAME_.
2. Create your launcher class, by default we pass _app uri_, _session bus_ and _service path_ to launcher constructor. And application run launcher _update_ update method and pass dict to it: 
```
{
   'progresss': float beetwen 0 and 1,
   'progress-visible': bool,
}
```
Launcher for unity as example:
```
class UnityLauncher(dbus.service.Object):
    def __init__(self, app_uri, *args, **kwargs):
        self.app_uri = app_uri
        self.data = {}
        dbus.service.Object.__init__(self, *args, **kwargs)

    def update(self, data):
        self.data = data
        self.Update(self.app_uri, data)

    @dbus.service.signal(
        dbus_interface='com.canonical.Unity.LauncherEntry',
        signature=("sa{sv}")
    )
    def Update(self, app_uri, properties):
        return

    @dbus.service.method(
        dbus_interface='com.canonical.Unity.LauncherEntry',
        in_signature="", out_signature="sa{sv}",
    )
    def Query(self):
        return self.app_uri, self.data
```
3. You can add you launcher to _launchers_ dict, like ``'ubuntu': UnityLauncher``. As dict key you need to use _$DESKTOP_SESSION_ variable.

## executable services
1. Create your service in _everpad/specific/DENAME_, as an example you can see [unity lens](https://github.com/nvbn/everpad/blob/master/everpad/specific/unity/lens.py) and [kde runner](https://github.com/nvbn/everpad/blob/master/everpad/specific/kde/everpad_runner.py)
2. Add it to _setup.py_ _entry_points_ section.
3. Put additional files in _data/_ and add them to _setup.py_.
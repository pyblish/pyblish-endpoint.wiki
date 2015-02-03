Simulate the effect of running a publish from within a host.

```python
import threading
import nuke


def manually_publish():
    import pyblish.api
    context = pyblish.api.Context()

    # Add instance manually
    instance = context.create_instance(name="MyInstance")
    instance.add(nuke.allNodes()[0])
    instance.set_data("family", "writeNodes")

    # Add validator manually
    class ValidateSomething(pyblish.api.Validator):
        hosts = ["nuke"]
        families = ["writeNodes"]
        def process_instance(self, instance):
            print "Processing instance: %s" % instance.name

    # Process manually
    for plugin in [ValidateSomething]:
        for instance, error in plugin().process(context):
            if error:
                raise error


def service(*args, **kwargs):
    nuke.executeInMainThreadWithResult(manually_publish, *args, **kwargs)

thread = threading.Thread(target=service,
                                       args=["MyInstance", "ValidateSomething"],
                                       kwargs={})
thread.start()
```
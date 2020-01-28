When you work with ioBroker.bshb you will often see states of type "object". This has several reasons.

One reason is that the content of these objects is often not stable and would require dynamic creation of objects.

Secondly, the adapter treats all Bosch devices the same, so that for example no distinction is made between thermostat or motion detector. This has the advantage that the adapter should also be compatible with new devices in the future.

This example will use the Bosch thermostat to show how these values can be handled.


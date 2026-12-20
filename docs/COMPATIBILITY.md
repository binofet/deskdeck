# Which Dell monitors can I use?

The browser preview and route planner work without a monitor. Live switching requires a controller matched to your exact model, firmware and wiring. **The only monitor used for DeskDeck hardware tests so far is the U5226KW.** A repository topic means we are interested in that model. It is never a compatibility guarantee.

## Development target

On one [Dell U5226KW](https://www.dell.com/en-us/shop/monitors/apd/dell-ultrasharp-52-thunderbolt-hub-monitor-u5226kw/u5226kw/15dkc) running M2T104, a separately configured development setup switched layouts and restored four picture-by-picture panes. A user confirmed the final four pictures, server input and pointer crossings. That result covers that desk. It does not establish a universal installer, uninterrupted USB during the switch, or successful recovery after every failure.

## Models worth testing next

| Model | What Dell documents | First useful test | DeskDeck live status |
| --- | --- | --- | --- |
| [U4323QE](https://www.dell.com/en-us/shop/monitors/apd/dell-ultrasharp-43-4k-usb-c-hub-monitor-u4323qe/u4323qe_monitor/ngpjy) | Up to four connected PCs, KVM and Auto KVM | Check which independent inputs can share the display, then try restoring a split after fullscreen | Untested |
| [U4924DW](https://www.dell.com/en-us/shop/monitors/apd/dell-ultrasharp-49-curved-usb-c-hub-monitor-u4924dw/u4924dw_monitor/5whwx) | Two PC sources, picture-by-picture and Auto KVM | Two computers side by side, then fullscreen and back | Untested |
| [U4025QW](https://www.dell.com/en-us/shop/dell-ultrasharp-40-curved-thunderbolt-hub-monitor-u4025qw/apd/210-bmdp/) | Thunderbolt hub, picture-by-picture and KVM | Two-source layout and USB ownership after changing video | Untested |
| [U3425WE](https://www.dell.com/en-us/shop/dell-ultrasharp-34-curved-thunderbolt-hub-monitor-u3425we/apd/210-bmds/) | Thunderbolt hub, picture-by-picture and KVM | Two-source layout and USB ownership after changing video | Untested |

The **U4323QE** is the closest candidate for a four-computer desk. Dell also describes splitting a *single* computer into four partitions using internal Multi-Stream Transport. That feature alone says nothing about four independent inputs. The other three models are good candidates for smaller desks. A two-computer layout would need its own profile and tests.

A monitor can support all the right menu choices and still use different input identifiers, USB routing or control commands. A successful command can also leave the wrong picture visible. Never reuse another model’s binding. Use the monitor’s own controls for the observations below.

## Report a model

[Open a compatibility report](https://github.com/binofet/deskdeck/issues/new?template=monitor.yml) with the model, firmware shown by the monitor, desktop OS and the ports in use. A description of normal menu behavior is useful even without DeskDeck installed.

1. Describe which inputs appear in the split you use and where the keyboard and mouse work.
2. If convenient, choose fullscreen and return to the split from the monitor menu. Note any duplicated or blank panes.
3. Record which computer actually receives input afterwards and whether manual correction was needed.

Leave out serial numbers, service tags, addresses, computer names, configuration files and unredacted screenshots. No firmware change, diagnostic dump or special utility is needed.

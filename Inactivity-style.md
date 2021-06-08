# Configuration
SimpleSTT's text bubble has two states:
1. Active - when you speak or type
2. Inactive - when nothing happens for some time

You can enable inactivity style and set timer in *global* editor tab.

**Params**
1. **Use inactivity style** - if enabled, text bubble will switch to inactive state when timer runs out
2. **Clear on inactivity** - clear text bubble when switching to inactive state, so the next time text bubble appears it will be empty.
3. **Inactivity timer** - how long text bubble should be in active state. **1000 equals 1 second.** Timer restarts on any action (typing or voice)

![global_tab](https://user-images.githubusercontent.com/3977499/121251941-1827e880-c8b0-11eb-9ffe-89991f2112f7.jpg)

# Customization
Almost every field has active and inactive state. By default, both states are linked.
You can split them by pressing button on the right.

First field is for *active state* and second is for *inactive*.

For example, we can split *opacity* field to make text bubble transparent when inactivity timer runs out.

![styles](https://user-images.githubusercontent.com/3977499/121253428-c41e0380-c8b1-11eb-859b-b42968b33073.jpg)
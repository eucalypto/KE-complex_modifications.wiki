
Here I will take notes of my research on how to get Noted Keyboard layout usable on Mac. I already use the Bone Layout, which can be installed via the official way from the neo homepage:
https://neo-layout.org/Download/


The installation is split into 2 Parts:

1. The keyboard layout itself. So that it can be selected among other keyboards in the system tray icon.
    This is done via the neo-layouts.dmg from https://neo-layout.org/Download/

2. The higher levels 3+
    The higher levels need special modification keys to be usable that are not there on common keyboard layouts. So On mac we currently have to use the Karabiner Elements app and import the neo2 rules according to
    https://neo-layout.org/Einrichtung/macOS/


For the 1) layout itself, there is a program Ukelele, that allows reasonably quickly to adjust the layout's keys. According to the Contribution page of Neo:
https://neo-layout.org/Beitragen/Treiber-KnowHow/#neokeylayout

The most tricky part is that on the right side, the Bone/Neo layouts have a different Mod3 key for the special character layer:


Noted:

![Image](https://github.com/user-attachments/assets/97ead72d-27fc-4834-a8c1-19429cc39c68)

Neo:

![Image](https://github.com/user-attachments/assets/42d19c45-6e13-48b1-8b81-c5e5977d3600)





On 
https://ke-complex-modifications.pqrs.org/?q=neo
I found another Neo complex modification file

https://github.com/pqrs-org/KE-complex_modifications/blob/main/public/json/neo_layouts_based_on_abc_extended_layout.json

With the description:
```
Rules for the [Neo2 keyboard layout](http://neo-layout.org/).

These modifications provide better shortcut support. However, due to using the ABC Extended layout, not all keys are implemented. Layer 5 and 6 are also missing, so in order to use those the other Neo2 modifications need to also enabled.

Both modification sets can be enabled at the same time, by changing the layout between ABC Extended and the corresponding Neo layout.
```

For me those new rules are only activating when I activate the "ABC - Extended" Keyboard layout, which seems to be a US layout for ANSI type keyboards. Those rules add the extra layers of Neo to that keyboard.

I can't get the extra rules to work with Neo, Bone or Noted Layouts.

Probably because

```
"input_sources": [
                {
                  "input_source_id": "^com\\.apple\\.keylayout\\.USExtended$"
                }
```

restricts the input source to the single layout.

BUT the good news is: When activating the ABC Extended layout, the correct button activates the 3rd layer as I want with Noted! 
# Add elements to the system's sheet

Your table uses sanity, luck, corruption or any rule the system's sheet has no place for? Add it to the sheet you already use. You copy a block of that sheet, put the copy wherever you want and choose what it shows. Since the copy takes its look from the sheet itself, it looks like it was always there.

![The D&D 5e sheet with three added elements: Sanity next to the abilities, a Luck bar below the hit dice and a Session notes box](/img/en/add-dnd5e-result.webp)

*In this sheet, **SAN**, **Luck** and **Session notes** are added elements. Everything else is the D&D 5e sheet itself.*

It works on the sheets of [D&D 5e](#d-d-5e), [Pathfinder 2e](#pathfinder-2e), [Daggerheart](#daggerheart) and [FateX](#fatex), and there is a step by step for each one below. The [tested versions](#tested-versions) are at the end of the page.

::: info How it works under the hood
Nothing of the system's sheet is replaced, and there is no ready-made copy of it inside the module. An added element reads the look of the block it copies every time the sheet is drawn, so when an update changes the system's look, your elements change with it. What you type in them is saved on the character by Sheet Tailor, apart from the system's own data.
:::

## Step by step

The images show D&D 5e. The steps are the same on every sheet.

![Half a minute of the whole thing: Charisma is copied, dragged before Strength, renamed to SAN and filled in](/media/18-add-elements-dnd5e.gif)

### 1. Choose the block to copy

1. Open the character and click **Customize sheet** (on D&D 5e and Daggerheart, it is in the menu at the top of the window, behind the three-dot button).
2. In **Added elements**, click **Add an element**.
3. Move the mouse over the sheet. The block that will be copied is highlighted. Click the one that looks like what you want: here, the Charisma score.

![The pointer over the Charisma score, which is highlighted, and the customizer asking for the block to copy](/img/en/add-dnd5e-pick.webp)

To copy a block from another tab of the sheet, click **Use the sheet**, open the tab, go back to **Select and move** and click the block. <kbd>Esc</kbd> or **Cancel** gives up.

### 2. Drag it to its place

The copy shows up next to the original. Drag it: an orange line shows where it will land.

![The copy being dragged, with an orange line before the Strength score](/img/en/add-dnd5e-drag.webp)

To take it to another tab, click **Move to another place**, then **Use the sheet**, open the tab, go back to **Select and move** and click where it goes.

### 3. Choose what it shows

Numbers of the copy already come as values to fill in. What is left is the name:

1. In **Name**, write what to call this element in the list.
2. Click the copy's label on the sheet, or choose it under **What it shows**.
3. Write the new text. Here, **SAN**.

![The Sanity element selected, with its parts in the panel: the SAN text and two values](/img/en/add-dnd5e-fill.webp)

Each part of the block can show something different. See [What each part can show](#what-each-part-can-show).

### 4. Widen the window, if needed

If the element does not fit, the panel says how many pixels are missing. Click **Widen the window**: the new width is saved with the customization.

![The notice saying that the window is too narrow, with the Widen the window button](/img/en/add-dnd5e-narrow.webp)

### 5. Save and use it

Click **Save customization** and close the customizer. Now type in the element as in any other field of the sheet. Everyone who opens the character's sheet sees it, and only those who can edit the character can change it.

## What each part can show

Select an element and then a part of it, on the sheet or in the list under **What it shows**.

| Option | What it does |
| --- | --- |
| **The same as the original** | Shows what the original block shows, and follows it. |
| **A text** | A fixed text, such as the name of the element. |
| **A value to fill in** | A field to type in: **Number**, **Single line** or **Multiple lines**. A checkbox stays a checkbox. |
| **A bar that fills up** | For bars: choose which values of the element are the current value and the maximum. |
| **Nothing (removed)** | Takes that part out of the copy. |

Under **Linked to**, each value to fill in has two options:

- **Custom value**: kept by Sheet Tailor on this character, under the name in **Key**. Two elements with the same key show the same value, for example on two tabs.
- **Character data**: a value the system already has, by its path, such as `system.attributes.hp.value`. Values the system calculates are read-only. See [Data links](/guide/data-links).

## Ideas to start with

### A resource with a bar

Copy a bar, such as **Hit Dice**. The copy comes ready: type the current value and the maximum, and the bar fills up by itself. Change the name and that's it.

![The Luck bar selected: the bar part follows Value 1 and Value 2 of the element](/img/en/add-dnd5e-bar.webp)

### A box for notes

Copy a box with a title and a list, such as **Tools**. The list becomes a field with **Multiple lines**. Change the title, and set the icon to **Nothing (removed)** if you don't want it.

![The Session notes box selected, with its list turned into a field with multiple lines](/img/en/add-dnd5e-notes.webp)

### A block that rolls

In **On click**, choose what happens when someone clicks the element:

- **Makes a roll of the system**: a check, a save, a skill and so on, with the system's own dialog and chat card. On D&D 5e, Pathfinder 2e, Daggerheart and FateX.
- **Rolls a formula**: for example `1d20 + 2`.
- **Uses an item**: a weapon, a spell or a feature of the character.

Here, a copy of Perception sits on the Effects tab and rolls Perception:

![The Effects tab of the D&D 5e sheet with a Perception row below the conditions, set to make a roll of the system](/img/en/add-dnd5e-roll.webp)

### A box to tick

Copy a checkbox, such as a FateX stress box. The copy has its own mark, which does not touch the original.

![A fourth box next to the physical stress boxes of the FateX sheet, with its number changed to 4](/img/en/add-fatex-check.webp)

## In each system

### D&D 5e

The example of the [step by step](#step-by-step) above. Good blocks to copy:

| To add | Copy |
| --- | --- |
| A score with a modifier (Sanity, Honor) | An ability score |
| A resource with a maximum (Luck, Corruption) | The **Hit Dice** bar |
| A box for text (notes, house rules) | The **Tools** box |
| A shortcut to a roll | A skill |

### Pathfinder 2e

**Customize sheet** is at the top of the sheet window.

**1.** Click **Add an element** and click an attribute, such as **Str**.

![The Strength attribute of the Pathfinder 2e sheet highlighted, to be copied](/img/en/add-pf2e-pick.webp)

**2.** Drag the copy to the end of the row, after **Cha**. The sheet fits six attributes on each line, so the seventh starts the next one.

![The copy being dragged to the right of Charisma, with an orange line](/img/en/add-pf2e-drag.webp)

**3.** Click the short name and write **San**. Then click the long name below the box, choose **A text** and write **Sanity**.

![The Sanity element selected, with its two texts and its value in the panel](/img/en/add-pf2e-fill.webp)

**4.** Save. In this example, **Luck** is a copy of the **Max HP** box of the sidebar, and **Session notes**, a copy of **Languages**.

![The Pathfinder 2e sheet with Sanity, Luck and Session notes added](/img/en/add-pf2e-result.webp)

### Daggerheart

**Customize sheet** is in the three-dot menu at the top of the window.

**1.** Click **Add an element** and click a trait, such as **Knowledge**.

![The Knowledge trait of the Daggerheart sheet highlighted, to be copied](/img/en/add-daggerheart-pick.webp)

**2.** Drag the copy to where you want it in the row of traits. Here, before **Agility**.

![The copy being dragged to the left of Agility, with an orange line](/img/en/add-daggerheart-drag.webp)

**3.** Click the name and write **Sanity**. Seven traits don't fit in the default window, so click **Widen the window** when the notice shows.

![The Sanity element selected, in a wider window](/img/en/add-daggerheart-fill.webp)

**4.** Save. **Luck**, below **Armor Slots**, is a copy of the **Proficiency** box.

![The Daggerheart sheet with Sanity and Luck added](/img/en/add-daggerheart-result.webp)

### FateX

**Customize sheet** is at the top of the sheet window.

**1.** Click **Add an element** and click a skill, such as **Athletics**.

![The Athletics skill of the FateX sheet highlighted, to be copied](/img/en/add-fatex-pick.webp)

**2.** Drag the copy to where you want it in the list. Here, above **Lore**.

![The copy being dragged above Lore, with an orange line](/img/en/add-fatex-drag.webp)

**3.** Click the name and write **Sanity**. The buttons a skill has on the sheet already come removed from the copy.

![The Sanity element selected, with its text, its value and the removed buttons](/img/en/add-fatex-fill.webp)

**4.** Save. **Luck**, in the header, is a copy of **Fate Points**, and **Session notes**, a copy of the **Consequences** box.

![The FateX sheet with Sanity, Luck and Session notes added](/img/en/add-fatex-result.webp)

## Change, duplicate or remove

Click the element on the sheet, or its name in **Added elements**:

- **Move to another place** or dragging takes it somewhere else.
- **The copy button** duplicates it, with values of its own.
- **The trash button** or <kbd>Delete</kbd> removes it. <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings it back.
- **Copied from** lists the bigger blocks around the copied one: click one to copy it instead.
- **Position** and **Style** work as for any block of the sheet. See [Customize sheet](/guide/customize-sheet#move-and-resize).

::: tip Replace a block of the sheet
Add your element, select the original block and turn on **Hidden**. The copy does not disappear with it.
:::

## Give it to the whole table

Added elements are part of the customization. When the GM uses **Save as a template for everyone**, every player can apply it and gets the same elements, each with values of their own. **Export customization** takes them along too. See [Templates and sharing](/guide/customize-sheet#templates-and-sharing).

## Tested versions

I tested adding elements with these versions:

| System | Foundry 13.351 | Foundry 14.369 |
| --- | --- | --- |
| D&D 5e | 5.3.3 | 6.0.6 |
| Pathfinder 2e | 7.12.2 | 8.6.0 |
| Daggerheart | 1.9.14 | 2.10.11 |
| FateX | 1.5.4 | 1.5.4 |

With another system, or another version of these, you can still add elements, and the customizer shows a notice that it was not tested. Check the result before you save.

## Good to know

- **The values are yours, not the system's.** A Sanity score you add does not enter the system's rules, and other rolls don't use it.
- **When the copied block is not on the sheet** (an item that is gone, a part the system no longer shows), the element is not drawn, but it is not lost: the panel marks it, and it comes back with the block. **Copied from** lets you choose another one.
- **Tidy 5e Sheets** works too, from version 0.8.1 of Sheet Tailor: tested with Tidy 13.10.5 on Foundry 13 (classic and Quadrone) and 14.1.2 on Foundry 14 (Quadrone). On the classic sheet, a copy of the block with languages and proficiencies can show the wrong row while the sheet is unlocked for editing; it goes back to normal when you lock it.
- **Sheets in their own window** keep the added elements: tested with the PopOut! module on Foundry 13 (D&D 5e, Tidy and FateX) and with Foundry 14's **Detach Window** (D&D 5e, Tidy and Daggerheart).
- **Going back to version 0.7:** it does not know added elements. They don't show there, and saving a customization in it removes them.

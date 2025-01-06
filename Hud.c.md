## **Section 1: Introduction and Overview**

### **1. Understanding the HUD**

**HUD (Heads-Up Display)** in a game refers to the on-screen interface that provides players with essential information without requiring them to navigate away from the main gameplay view. In **The Legend of Zelda: A Link to the Past**, the HUD displays various elements such as:

- **Health (Hearts):** Indicates Link's current health status.
- **Magic Meter:** Shows the amount of magic power available for casting spells or using magic-based items.
- **Inventory Items:** Displays items like bombs, arrows, shields, etc., that Link can use.
- **Rupees:** The in-game currency used for purchasing items or services.
- **Keys:** Used to unlock doors within dungeons or other restricted areas.

The HUD is crucial for providing real-time feedback to the player, allowing them to make informed decisions during gameplay.

### **2. Overview of hud.c**

hud.c is responsible for managing the HUD in your **snesrev zelda3** project. It handles the rendering, updating, and interaction of various HUD elements based on Link's current status and player inputs. Here's a high-level overview of what the code accomplishes:

1. **Rendering HUD Elements:**
   - Draws health hearts, magic meters, inventory items, rupees, and keys on the screen.
   - Uses tile-based graphics to represent different HUD components.

2. **Updating HUD States:**
   - Reflects changes in Link's health, magic, and inventory in real-time.
   - Handles animations like flashing circles around selected items or heart refill animations.

3. **Handling User Inputs:**
   - Allows players to navigate through inventory items using buttons.
   - Enables switching between items, selecting items for use, and opening submenus like the bottle menu.

4. **State Management:**
   - Utilizes a state machine (`overworld_map_state`) to manage different HUD states such as initialization, normal operation, menu interactions, and closing the HUD.

5. **Sound Effects:**
   - Plays sound effects to provide audio feedback for actions like item switching or menu navigation.

6. **Memory Management:**
   - Manages the placement of HUD tiles in VRAM (Video RAM) to ensure that HUD elements are correctly displayed on the screen.

### **3. Breaking Down the Code**

To make the code more understandable, we'll dissect it into its key components, providing both simplified and detailed explanations for each part.

---

## **Section 2: Data Structures and Constants**

Understanding the data structures and constants used in the HUD system is essential for grasping how the HUD operates and interacts with other game components. This section breaks down the key structures and constants, explaining their roles and how they facilitate HUD functionality.

### **a. Data Structures**

#### **1. `ItemBoxGfx` Structure**

```c
typedef struct ItemBoxGfx {
  uint16 v[4];
} ItemBoxGfx;
```

- **Simplified Explanation:**
  - The `ItemBoxGfx` structure holds graphic data for HUD items. Each `ItemBoxGfx` contains four 16-bit values (`uint16 v[4]`), which likely correspond to specific tiles or graphics used to represent different items on the HUD.

- **Detailed Explanation:**
  - **Purpose:**
    - This structure is designed to encapsulate all the graphical information needed to display an item within the HUD. Each element in the `v` array represents a tile index that, when combined, form the complete image of an item.
  
  - **Components:**
    - **`uint16 v[4]`:**
      - **Description:** An array of four 16-bit values.
      - **Function:** Each value in the array corresponds to a specific tile in the game's tile set. By arranging these tiles in a particular order and position, the HUD can accurately render the visual representation of an item, such as a sword or shield.
  
  - **Usage Example:**
    - When rendering the **Boomerang** on the HUD:
      ```c
      static const ItemBoxGfx kHudItemBox_Boomerang = {
        .v = {0x20A0, 0x20A1, 0x20A2, 0x20A3}
      };
      ```
      - **Explanation:** This initializes an `ItemBoxGfx` for the Boomerang by specifying four tile indices that, when drawn together, display the Boomerang icon on the HUD.

#### **2. Enumerations for HUD States and Items**

##### **a. HUD States Enumeration**

```c
typedef enum {
  HUD_STATE_CLEAR = 0,
  HUD_STATE_INIT,
  HUD_STATE_BRING_MENU_DOWN,
  HUD_STATE_CHOOSE_NEXT_MODE,
  HUD_STATE_NORMAL_MENU,
  HUD_STATE_UPDATE_HUD,
  HUD_STATE_CLOSE_MENU,
  HUD_STATE_GOTO_BOTTLE_MENU,
  HUD_STATE_INIT_BOTTLE_MENU,
  HUD_STATE_EXPAND_BOTTLE_MENU,
  HUD_STATE_BOTTLE_MENU,
  HUD_STATE_ERASE_BOTTLE_MENU,
  HUD_STATE_RESTORE_NORMAL_MENU
} HudState;
```

- **Simplified Explanation:**
  - This enumeration defines the various states the HUD can be in, such as initializing, updating, or closing. Each state corresponds to a specific phase in the HUD's lifecycle.

- **Detailed Explanation:**
  - **Purpose:**
    - Enumerations like `HudState` provide a clear and organized way to manage the different operational phases of the HUD. By assigning meaningful names to each state, the code becomes more readable and maintainable.
  
  - **States Defined:**
    - **`HUD_STATE_CLEAR` (`0`):**
      - **Description:** Initial state where the HUD begins the process of being cleared or reset.
    - **`HUD_STATE_INIT`:**
      - **Description:** State responsible for initializing HUD components when the game starts or a new area is entered.
    - **`HUD_STATE_BRING_MENU_DOWN`:**
      - **Description:** Animates the HUD menu sliding down into view.
    - **`HUD_STATE_CHOOSE_NEXT_MODE`:**
      - **Description:** Determines the next HUD mode based on current conditions or player actions.
    - **`HUD_STATE_NORMAL_MENU`:**
      - **Description:** Handles standard HUD interactions, such as navigating the inventory or selecting items.
    - **`HUD_STATE_UPDATE_HUD`:**
      - **Description:** Updates HUD elements to reflect changes in Link's status or inventory.
    - **`HUD_STATE_CLOSE_MENU`:**
      - **Description:** Animates the HUD menu sliding up out of view to close it.
    - **`HUD_STATE_GOTO_BOTTLE_MENU`:**
      - **Description:** Transitions to the bottle selection submenu within the HUD.
    - **`HUD_STATE_INIT_BOTTLE_MENU`:**
      - **Description:** Initializes the bottle menu components.
    - **`HUD_STATE_EXPAND_BOTTLE_MENU`:**
      - **Description:** Expands the bottle menu, possibly revealing more options or details.
    - **`HUD_STATE_BOTTLE_MENU`:**
      - **Description:** Manages interactions within the bottle submenu, such as selecting which bottle to use.
    - **`HUD_STATE_ERASE_BOTTLE_MENU`:**
      - **Description:** Removes the bottle submenu from the HUD display.
    - **`HUD_STATE_RESTORE_NORMAL_MENU`:**
      - **Description:** Restores the main HUD menu after exiting the bottle submenu.

  - **Usage Example:**
    - When Link opens the inventory, the HUD transitions through states like `HUD_STATE_INIT`, `HUD_STATE_BRING_MENU_DOWN`, and finally `HUD_STATE_NORMAL_MENU` to allow item selection.

##### **b. HUD Items Enumeration**

```c
typedef enum {
  HUD_ITEM_NONE = 0,
  HUD_ITEM_SWORD,
  HUD_ITEM_BOW,
  HUD_ITEM_BOOMERANG,
  HUD_ITEM_SHIELD,
  HUD_ITEM_BOMB,
  HUD_ITEM_ARROW,
  HUD_ITEM_HOOKSHOT,
  HUD_ITEM_TORCH,
  HUD_ITEM_MAP,
  HUD_ITEM_COMPASS,
  HUD_ITEM_BOTTLE1,
  HUD_ITEM_BOTTLE2,
  HUD_ITEM_BOTTLE3,
  HUD_ITEM_BOTTLE4,
  HUD_ITEM_MAGIC,
  HUD_ITEM_KEY,
  HUD_ITEM_FLUTE,
  HUD_ITEM_SHOVEL,
  HUD_ITEM_MIRROR,
  HUD_ITEM_CRYSTAL,
  // ... additional items as needed
} HudItem;
```

- **Simplified Explanation:**
  - This enumeration lists all the possible items that can appear in the HUD, such as the sword, bow, boomerang, and various bottles. Each item is assigned a unique identifier.

- **Detailed Explanation:**
  - **Purpose:**
    - Enumerations like `HudItem` provide a structured way to reference different items within the HUD system. By using named constants, the code becomes more intuitive and less error-prone compared to using raw numeric values.
  
  - **Items Defined:**
    - **`HUD_ITEM_NONE` (`0`):**
      - **Description:** Represents the absence of an item; used when no item is selected.
    - **`HUD_ITEM_SWORD`:**
      - **Description:** Represents the Master Sword.
    - **`HUD_ITEM_BOW`:**
      - **Description:** Represents the Bow used for firing arrows.
    - **`HUD_ITEM_BOOMERANG`:**
      - **Description:** Represents the Boomerang for ranged attacks.
    - **`HUD_ITEM_SHIELD`:**
      - **Description:** Represents the Shield for defense.
    - **`HUD_ITEM_BOMB`:**
      - **Description:** Represents Bombs used for defeating enemies or breaking obstacles.
    - **`HUD_ITEM_ARROW`:**
      - **Description:** Represents Arrows used in conjunction with the Bow.
    - **`HUD_ITEM_HOOKSHOT`:**
      - **Description:** Represents the Hookshot for grappling and pulling items.
    - **`HUD_ITEM_TORCH`:**
      - **Description:** Represents the Torch for lighting dark areas.
    - **`HUD_ITEM_MAP`:**
      - **Description:** Represents the Map of the current area or dungeon.
    - **`HUD_ITEM_COMPASS`:**
      - **Description:** Represents the Compass indicating the location of key objectives.
    - **`HUD_ITEM_BOTTLE1` to `HUD_ITEM_BOTTLE4`:**
      - **Description:** Represents up to four Bottles used for storing items like potions or fairies.
    - **`HUD_ITEM_MAGIC`:**
      - **Description:** Represents the Magic Meter for casting spells.
    - **`HUD_ITEM_KEY`:**
      - **Description:** Represents Keys used to unlock doors within dungeons.
    - **`HUD_ITEM_FLUTE`:**
      - **Description:** Represents the Flute (or Ocarina) used for playing tunes that trigger events.
    - **`HUD_ITEM_SHOVEL`:**
      - **Description:** Represents the Shovel used for digging or uncovering hidden items.
    - **`HUD_ITEM_MIRROR`:**
      - **Description:** Represents the Magic Mirror used for fast travel or revealing secrets.
    - **`HUD_ITEM_CRYSTAL`:**
      - **Description:** Represents Crystals collected as part of Link's quest.
    - **Additional Items:**
      - The enumeration can be extended with more items as needed to accommodate future game features or expansions.

  - **Usage Example:**
    - When Link equips the **Hookshot**, the HUD system sets `hud_cur_item` to `HUD_ITEM_HOOKSHOT`, and the corresponding icon is displayed on the screen.

### **b. Constants**

#### **1. HUD Tile Constants**

```c
#define HUD_TILE_EMPTY 0x207F
#define HUD_TILE_BORDER_CORNER 0x20FB
#define HUD_TILE_BORDER_VERTICAL 0x20FC
#define HUD_TILE_BORDER_HORIZONTAL 0x20F9
#define HUD_TILE_BACKGROUND 0x24F5
```

- **Simplified Explanation:**
  - These constants represent specific tile indices used to draw different parts of the HUD, such as empty spaces, borders, and backgrounds.

- **Detailed Explanation:**
  - **Purpose:**
    - Constants like these provide meaningful names to specific tile indices, making the code easier to read and maintain. Instead of using raw numbers, developers can refer to these tiles by their purpose.
  
  - **Tiles Defined:**
    - **`HUD_TILE_EMPTY` (`0x207F`):**
      - **Description:** Represents an empty or blank tile in the HUD. Used to clear sections or indicate no item is present.
    - **`HUD_TILE_BORDER_CORNER` (`0x20FB`):**
      - **Description:** Tile index for the corners of the HUD box, ensuring sharp and consistent corners.
    - **`HUD_TILE_BORDER_VERTICAL` (`0x20FC`):**
      - **Description:** Tile index for the vertical edges of the HUD box, creating the left and right borders.
    - **`HUD_TILE_BORDER_HORIZONTAL` (`0x20F9`):**
      - **Description:** Tile index for the horizontal edges of the HUD box, forming the top and bottom borders.
    - **`HUD_TILE_BACKGROUND` (`0x24F5`):**
      - **Description:** Tile index used to fill the interior of the HUD box, providing a consistent background for items and information.

  - **Usage Example:**
    - When drawing a bordered box on the HUD, these constants are used to place the correct border tiles at the appropriate positions.

#### **2. Palette Constants**

```c
#define PALETTE_DEFAULT 0
#define PALETTE_SELECTED 1
#define PALETTE_HIGHLIGHT 2
```

- **Simplified Explanation:**
  - These constants define different color palettes used to colorize HUD elements, allowing for visual differentiation like highlighting selected items.

- **Detailed Explanation:**
  - **Purpose:**
    - Palette constants assign specific color schemes to HUD elements, enhancing visual clarity and user experience. By using different palettes, the HUD can indicate states like selection or emphasis without changing the actual tile graphics.
  
  - **Palettes Defined:**
    - **`PALETTE_DEFAULT` (`0`):**
      - **Description:** The standard color palette applied to most HUD elements, ensuring a cohesive and neutral appearance.
    - **`PALETTE_SELECTED` (`1`):**
      - **Description:** Palette used for highlighting the currently selected item or active section within the HUD, making it stand out.
    - **`PALETTE_HIGHLIGHT` (`2`):**
      - **Description:** An alternative palette for additional emphasis or special effects on specific HUD elements, such as flashing indicators.

  - **Usage Example:**
    - When Link selects the **Boomerang** from his inventory, the HUD uses `PALETTE_SELECTED` to highlight the Boomerang's icon, making it easily noticeable.

#### **3. HUD Positioning Constants**

```c
#define HUD_X_START 2
#define HUD_Y_START 1
#define HUD_WIDTH 20
#define HUD_HEIGHT 19
```

- **Simplified Explanation:**
  - These constants determine where the HUD starts on the screen and its overall size, ensuring that all HUD elements are correctly positioned and scaled.

- **Detailed Explanation:**
  - **Purpose:**
    - Positioning constants define the layout of the HUD on the screen, ensuring that elements like health hearts, magic meters, and inventory items are placed in their designated areas without overlap or misalignment.
  
  - **Positioning Defined:**
    - **`HUD_X_START` (`2`):**
      - **Description:** The starting X-coordinate for the HUD on the screen, determining how far from the left edge the HUD begins.
    - **`HUD_Y_START` (`1`):**
      - **Description:** The starting Y-coordinate for the HUD on the screen, setting the vertical position of the HUD.
    - **`HUD_WIDTH` (`20`):**
      - **Description:** The width of the HUD in tiles, defining how many tiles horizontally the HUD spans.
    - **`HUD_HEIGHT` (`19`):**
      - **Description:** The height of the HUD in tiles, specifying the vertical span of the HUD.

  - **Usage Example:**
    - When initializing the HUD, these constants are used to set the base position and size, ensuring that all HUD elements are rendered within the defined boundaries.

#### **4. Item Count Constants**

```c
#define KHUD_ITEM_COUNT 24
#define KHUD_MAX_ITEMS 4
```

- **Simplified Explanation:**
  - These constants define the total number of items the HUD can display and the maximum number of items that can be actively highlighted or used at once.

- **Detailed Explanation:**
  - **Purpose:**
    - Item count constants set limits for the inventory system, ensuring that the HUD only handles a manageable number of items and prevents overflow or display issues.
  
  - **Constants Defined:**
    - **`KHUD_ITEM_COUNT` (`24`):**
      - **Description:** The total number of items that can be displayed within the HUD. This sets the upper limit for the inventory size.
    - **`KHUD_MAX_ITEMS` (`4`):**
      - **Description:** The maximum number of items that can be simultaneously active or highlighted within the HUD. This could correspond to quick-access slots or favorite items.

  - **Usage Example:**
    - If Link acquires a new item and the inventory is full (`KHUD_ITEM_COUNT`), the system might prevent adding more items or require the player to discard an existing one.

### **c. Memory Layout Constants**

```c
#define HUD_VRAM_START 0x1000
#define HUD_BUFFER_SIZE 165
#define HUDXY(x, y) ((y) * 20 + (x))
```

- **Simplified Explanation:**
  - These constants manage how HUD data is stored in video memory, specifying where it starts, its size, and how to calculate positions within the HUD's grid.

- **Detailed Explanation:**
  - **Purpose:**
    - Memory layout constants are crucial for efficient rendering and updating of the HUD. They define how data is organized in VRAM, allowing the system to access and modify HUD elements accurately.
  
  - **Constants Defined:**
    - **`HUD_VRAM_START` (`0x1000`):**
      - **Description:** The starting address in VRAM where the HUD's tile data is stored.
      - **Usage:** Facilitates direct memory access for rendering HUD elements, ensuring that the HUD occupies a specific and reserved section of video memory.
    - **`HUD_BUFFER_SIZE` (`165`):**
      - **Description:** The total number of tiles allocated for the HUD in the tile buffer.
      - **Usage:** Ensures that enough memory is reserved for all HUD components without causing overflow or conflicts with other game elements.
    - **`HUDXY(x, y)` Macro:**
      - **Definition:** `((y) * 20 + (x))`
      - **Purpose:** Converts 2D coordinates `(x, y)` into a 1D array index based on the HUD's width of 20 tiles.
      - **Usage:** Simplifies the process of accessing specific tiles within the HUD's buffer by allowing the use of grid coordinates instead of raw indices.
      
      **Example:**
      - To access the tile at position `(5, 10)`:
        ```c
        int index = HUDXY(5, 10); // (10 * 20) + 5 = 205
        uint16 tile = hud_tile_indices_buffer[index];
        ```

### **d. Palette Shift Constants**

```c
#define PALETTE_SHIFT 10
```

- **Simplified Explanation:**
  - This constant defines how much the palette value should be shifted to align correctly with the tile attributes in VRAM.

- **Detailed Explanation:**
  - **Purpose:**
    - In SNES programming, tile attributes (such as palette information) are often stored in specific bit positions within a tile index. The `PALETTE_SHIFT` constant ensures that palette values are correctly positioned when combined with tile indices.
  
  - **Usage Example:**
    ```c
    uint8 palette = PALETTE_SELECTED;
    uint16 tile_with_palette = tile_index | (palette << PALETTE_SHIFT);
    ```
    - **Explanation:** This combines the tile index with the palette information by shifting the palette value to the correct bit position and then performing a bitwise OR operation.

### **e. Feature Flags Constants**

```c
#define FEATURE_SWITCH_LR 0x01
#define FEATURE_SHOW_MAX_ITEMS_IN_YELLOW 0x02
#define FEATURE_SWITCH_LR_LIMIT 0x04
#define FEATURE_NEW_STYLE_INVENTORY 0x08
```

- **Simplified Explanation:**
  - These constants represent different features that can be enabled or disabled within the HUD system, such as switching items with the L/R buttons or highlighting maximum items.

- **Detailed Explanation:**
  - **Purpose:**
    - Feature flags allow for flexible configuration of the HUD's behavior. By using bitwise flags, multiple features can be enabled or disabled independently without affecting each other.
  
  - **Flags Defined:**
    - **`FEATURE_SWITCH_LR` (`0x01`):**
      - **Description:** Enables the ability to switch items using the L and R buttons.
    - **`FEATURE_SHOW_MAX_ITEMS_IN_YELLOW` (`0x02`):**
      - **Description:** Highlights items that have reached their maximum capacity in yellow, providing visual cues to the player.
    - **`FEATURE_SWITCH_LR_LIMIT` (`0x04`):**
      - **Description:** Limits the item-switching functionality based on certain conditions, such as item position or category.
    - **`FEATURE_NEW_STYLE_INVENTORY` (`0x08`):**
      - **Description:** Activates a new style for the inventory display, potentially offering a different layout or additional features.

  - **Usage Example:**
    ```c
    uint8 enhanced_features0 = FEATURE_SWITCH_LR | FEATURE_SHOW_MAX_ITEMS_IN_YELLOW;
    
    if (enhanced_features0 & FEATURE_SWITCH_LR) {
      // Enable L and R button item switching
    }
    
    if (enhanced_features0 & FEATURE_SHOW_MAX_ITEMS_IN_YELLOW) {
      // Highlight max items in yellow
    }
    ```

### **f. Sound Effect Constants**

```c
#define SOUND_EFFECT_UPDATE_HUD 18
#define SOUND_EFFECT_ITEM_SWITCH 32
#define SOUND_EFFECT_CLOSE_MENU 17
#define SOUND_EFFECT_OPEN_MENU 32
```

- **Simplified Explanation:**
  - These constants map to specific sound effect codes used when certain HUD actions occur, such as updating the HUD, switching items, or opening/closing menus.

- **Detailed Explanation:**
  - **Purpose:**
    - Sound effect constants ensure consistency and readability when triggering audio cues related to HUD interactions. Instead of using raw numbers, descriptive names clarify which sound is being played.
  
  - **Sounds Defined:**
    - **`SOUND_EFFECT_UPDATE_HUD` (`18`):**
      - **Description:** Plays a sound when the HUD is updated, providing auditory feedback to the player.
    - **`SOUND_EFFECT_ITEM_SWITCH` (`32`):**
      - **Description:** Plays a sound when the player switches between items, enhancing the interactive experience.
    - **`SOUND_EFFECT_CLOSE_MENU` (`17`):**
      - **Description:** Plays a sound when the HUD menu is closed.
    - **`SOUND_EFFECT_OPEN_MENU` (`32`):**
      - **Description:** Plays a sound when the HUD menu is opened.
  
  - **Usage Example:**
    ```c
    sound_effect_2 = SOUND_EFFECT_ITEM_SWITCH;
    ```
    - **Explanation:** This line triggers the item-switching sound effect, signaling to the player that their action was successful.

### **g. Inventory Order Array**

```c
uint8 hud_inventory_order[24] = {0};
```

- **Simplified Explanation:**
  - This array determines the order in which items appear in the HUD's inventory. It allows for dynamic rearrangement based on player preferences or game events.

- **Detailed Explanation:**
  - **Purpose:**
    - The `hud_inventory_order` array manages the sequence of items displayed in the HUD, facilitating easy access and organization. By modifying the order, the game can prioritize certain items or allow players to customize their inventory layout.
  
  - **Structure:**
    - **`uint8 hud_inventory_order[24]`:**
      - **Description:** An array of 24 unsigned 8-bit integers, each representing an item's identifier.
      - **Initialization:** Initially set to all zeros, indicating that no items are ordered. During initialization, this array is populated with the IDs of items Link possesses, determining their display order in the HUD.
  
  - **Usage Example:**
    ```c
    for (int i = 0; i < 24; i++) {
      hud_inventory_order[i] = i + 1;
    }
    ```
    - **Explanation:** This loop initializes the inventory order so that each slot corresponds to a specific item ID, starting from 1 up to 24.

### **h. Timer and State Variables**

```c
uint8 timer_for_flashing_circle = 0;
uint8 animate_heart_refill_countdown = 0;
uint8 animate_heart_refill_countdown_subpos = 0;
```

- **Simplified Explanation:**
  - These variables manage the timing for animations and state transitions within the HUD, such as flashing effects or heart refill animations.

- **Detailed Explanation:**
  - **Purpose:**
    - Timer and state variables control the pacing and sequencing of HUD animations and transitions. They ensure that visual effects occur smoothly and at the intended intervals.
  
  - **Variables Defined:**
    - **`timer_for_flashing_circle` (`uint8`):**
      - **Description:** Controls the duration and frequency of the flashing circle effect around selected items.
      - **Usage:** Incremented each frame to manage when the circle should flash or change its appearance.
    - **`animate_heart_refill_countdown` (`uint8`):**
      - **Description:** Manages the countdown for the heart refill animation when Link regains health.
      - **Usage:** Decrements over time to time the animation frames correctly.
    - **`animate_heart_refill_countdown_subpos` (`uint8`):**
      - **Description:** Tracks the sub-position within the heart refill animation cycle, allowing for smooth transitions between animation frames.
      - **Usage:** Updated alongside the countdown to determine which part of the animation to display next.

  - **Usage Example:**
    ```c
    timer_for_flashing_circle++;
    if (timer_for_flashing_circle & 0x10) {
      // Trigger flashing circle effect
    }
    ```
    - **Explanation:** This snippet increments the flashing circle timer and triggers the effect when a specific condition is met (e.g., every 16 frames).

### **i. Additional Constants**

```c
#define MAX_RUPEES 9999
#define MAX_BOMBS 99
#define MAX_ARROWS 99
#define MAX_KEYS 99
```

- **Simplified Explanation:**
  - These constants define the maximum number of rupees, bombs, arrows, and keys that Link can carry, preventing resource overflow and ensuring proper display formatting.

- **Detailed Explanation:**
  - **Purpose:**
    - Maximum constants set upper limits for Link's resources, ensuring that the HUD accurately reflects the game's intended balance and mechanics.
  
  - **Constants Defined:**
    - **`MAX_RUPEES` (`9999`):**
      - **Description:** The highest number of rupees Link can hold.
    - **`MAX_BOMBS` (`99`):**
      - **Description:** The maximum number of bombs Link can carry.
    - **`MAX_ARROWS` (`99`):**
      - **Description:** The maximum number of arrows Link can stock.
    - **`MAX_KEYS` (`99`):**
      - **Description:** The maximum number of keys Link can possess.
  
  - **Usage Example:**
    ```c
    if (link_rupees_actual > MAX_RUPEES) {
      link_rupees_actual = MAX_RUPEES;
    }
    ```
    - **Explanation:** This check ensures that Link's rupee count does not exceed the maximum limit, maintaining game balance.

### **j. Memory Layout Constants**

```c
#define HUD_VRAM_START 0x1000
#define HUD_BUFFER_SIZE 165
#define HUDXY(x, y) ((y) * 20 + (x))
```

- **Simplified Explanation:**
  - These constants manage how HUD data is stored in video memory, specifying where it starts, its size, and how to calculate positions within the HUD's grid.

- **Detailed Explanation:**
  - **Purpose:**
    - Memory layout constants are crucial for efficient rendering and updating of the HUD. They define how data is organized in VRAM, allowing the system to access and modify HUD elements accurately.
  
  - **Constants Defined:**
    - **`HUD_VRAM_START` (`0x1000`):**
      - **Description:** The starting address in VRAM where the HUD's tile data is stored.
      - **Usage:** Facilitates direct memory access for rendering HUD elements, ensuring that the HUD occupies a specific and reserved section of video memory.
    - **`HUD_BUFFER_SIZE` (`165`):**
      - **Description:** The total number of tiles allocated for the HUD in the tile buffer.
      - **Usage:** Ensures that enough memory is reserved for all HUD components without causing overflow or conflicts with other game elements.
    - **`HUDXY(x, y)` Macro:**
      - **Definition:** `((y) * 20 + (x))`
      - **Purpose:** Converts 2D coordinates `(x, y)` into a 1D array index based on the HUD's width of 20 tiles.
      - **Usage:** Simplifies the process of accessing specific tiles within the HUD's buffer by allowing the use of grid coordinates instead of raw indices.
      
      **Example:**
      - To access the tile at position `(5, 10)`:
        ```c
        int index = HUDXY(5, 10); // (10 * 20) + 5 = 205
        uint16 tile = hud_tile_indices_buffer[index];
        ```

---

### **Summary of Data Structures and Constants**

- **`ItemBoxGfx` Structure:**
  - Holds the graphic tile indices for HUD items, enabling the display of various items like swords and shields.

- **Enumerations:**
  - **`HudState`:** Defines the different operational states of the HUD, managing transitions and behaviors.
  - **`HudItem`:** Lists all possible items that can appear in the HUD, providing clear identifiers for each.

- **Constants:**
  - **HUD Tile Constants:** Define specific tile indices for drawing HUD elements like borders and backgrounds.
  - **Palette Constants:** Assign color palettes to HUD elements for visual differentiation.
  - **HUD Positioning Constants:** Set the starting position and size of the HUD on the screen.
  - **Item Count Constants:** Limit the number of items displayed and actively used within the HUD.
  - **Memory Layout Constants:** Manage the storage and access of HUD data within video memory.
  - **Palette Shift Constants:** Ensure correct alignment of palette information with tile indices.
  - **Feature Flags Constants:** Enable or disable specific HUD features, allowing for flexible configuration.
  - **Sound Effect Constants:** Associate specific sounds with HUD actions, enhancing user feedback.

- **Arrays:**
  - **`hud_inventory_order`:** Determines the sequence of items in the HUD's inventory display, allowing for dynamic rearrangement based on player actions or game events.

- **Timer and State Variables:**
  - Manage the timing of animations and state transitions, ensuring smooth and responsive HUD behavior.

- **Additional Constants:**
  - Set maximum limits for Link's resources like rupees, bombs, arrows, and keys, maintaining game balance and preventing display issues.

---



## **Section 3: HUD Update Functions**

The HUD (Heads-Up Display) is a dynamic component that continuously reflects Link's current status, including health, magic, inventory items, and more. This section delves into the primary functions responsible for updating these elements, ensuring that the HUD remains accurate and responsive to in-game events.

### **a. `Hud_Update_Hearts` Function**

```c
static void Hud_Update_Hearts() {
  int heart_count = (link_health_current + 3) / 4;
  int max_hearts = link_health_max / 4;
  
  // Update heart icons based on current and maximum health
  for (int i = 0; i < max_hearts; i++) {
    if (i < heart_count) {
      hud_tile_indices_buffer[HUDXY(i, 0)] = kHeartFullTile | (0x90 << PALETTE_SHIFT);
    } else {
      hud_tile_indices_buffer[HUDXY(i, 0)] = kHeartEmptyTile | (0x90 << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_Update_Hearts` function updates the heart icons on the HUD to reflect Link's current health. It calculates how many full and empty hearts should be displayed based on Link's current and maximum health and updates each heart icon accordingly.

- **Detailed Explanation:**
  - **Variables and Calculations:**
    - **`heart_count`:** Calculates the number of full hearts by dividing Link's current health by 4 (assuming each heart represents 4 health points).
    - **`max_hearts`:** Determines the maximum number of hearts based on Link's maximum health.
  
  - **Updating Heart Icons:**
    - The function loops through each heart slot up to `max_hearts`.
    - For each heart:
      - If the current index `i` is less than `heart_count`, it sets the heart tile to `kHeartFullTile` with the default palette.
      - Otherwise, it sets the heart tile to `kHeartEmptyTile` with the default palette.
  
  - **Tile Index Assignment:**
    - **`hud_tile_indices_buffer[HUDXY(i, 0)]`:** Determines the exact position in the HUD's tile buffer to update the heart icon.
    - **`kHeartFullTile | (0x90 << PALETTE_SHIFT)`:** Combines the full heart tile index with the palette information.
    - **`kHeartEmptyTile | (0x90 << PALETTE_SHIFT)`:** Combines the empty heart tile index with the palette information.
  
  - **Purpose:**
    - **Visual Representation:** Provides a clear visual indicator of Link's health status.
    - **Real-Time Updates:** Ensures that as Link takes damage or heals, the HUD accurately reflects these changes without delay.

### **b. `Hud_Update_Magic` Function**

```c
static void Hud_Update_Magic() {
  int magic_level = link_magic / 4;
  int max_magic = link_magic_max / 4;
  
  for (int i = 0; i < max_magic; i++) {
    if (i < magic_level) {
      hud_tile_indices_buffer[HUDXY(i, 1)] = kMagicFullTile | (0x90 << PALETTE_SHIFT);
    } else {
      hud_tile_indices_buffer[HUDXY(i, 1)] = kMagicEmptyTile | (0x90 << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_Update_Magic` function updates the magic meter on the HUD by calculating the number of filled and empty magic units based on Link's current and maximum magic levels. It then updates the corresponding magic tiles to visually represent these values.

- **Detailed Explanation:**
  - **Variables and Calculations:**
    - **`magic_level`:** Calculates the number of filled magic units by dividing Link's current magic by 4.
    - **`max_magic`:** Determines the maximum number of magic units based on Link's maximum magic.
  
  - **Updating Magic Tiles:**
    - The function loops through each magic slot up to `max_magic`.
    - For each magic unit:
      - If the current index `i` is less than `magic_level`, it sets the magic tile to `kMagicFullTile` with the default palette.
      - Otherwise, it sets the magic tile to `kMagicEmptyTile` with the default palette.
  
  - **Tile Index Assignment:**
    - **`hud_tile_indices_buffer[HUDXY(i, 1)]`:** Determines the exact position in the HUD's tile buffer to update the magic unit.
    - **`kMagicFullTile | (0x90 << PALETTE_SHIFT)`:** Combines the full magic tile index with the palette information.
    - **`kMagicEmptyTile | (0x90 << PALETTE_SHIFT)`:** Combines the empty magic tile index with the palette information.
  
  - **Purpose:**
    - **Visual Feedback:** Allows players to easily monitor Link's magic availability for casting spells or using magic-based items.
    - **Dynamic Updates:** Reflects real-time changes in Link's magic, such as when magic is consumed or replenished.

### **c. `Hud_Update_Inventory` Function**

```c
static void Hud_Update_Inventory() {
  uint8 d[4];
  Hud_IntToDecimal(link_rupees_actual, d);
  
  uint16 *dst = &hud_tile_indices_buffer[HUDXY(8, 0)];
  uint8 inv_offs = d[0] == 0x90 ? 1 : 0;
  CopyTilesForSwitchLR(inv_offs);
  CopyTilesToBuffer(dst, kHudInventoryBg, 8, 2);
  
  // Update rupees display
  uint16 base_tile = base_tiles[link_rupees_actual == MaxRupees()];
  if (inv_offs == 0) {
    dst[HUDXY(-1, 1)] = base_tile | d[0];
  }
  dst[HUDXY(0, 1)] = base_tile | d[1];
  dst[HUDXY(1, 1)] = base_tile | d[2];
  dst[HUDXY(2, 1)] = base_tile | d[3];
  
  // Update bombs display
  Hud_IntToDecimal(link_item_bombs, d);
  base_tile = base_tiles[link_item_bombs == kMaxBombsForLevel[link_bomb_upgrades]];
  dst[HUDXY(4, 1)] = base_tile | d[2];
  dst[HUDXY(5, 1)] = base_tile | d[3];
  
  // Update arrows display
  Hud_IntToDecimal(link_num_arrows, d);
  base_tile = base_tiles[link_num_arrows == kMaxArrowsForLevel[link_arrow_upgrades]];
  dst[HUDXY(7, 1)] = base_tile | d[2];
  dst[HUDXY(8, 1)] = base_tile | d[3];
  
  // Update keys display
  d[3] = 0x7f;
  if (link_num_keys != 0xff)
    Hud_IntToDecimal(link_num_keys, d);
  dst[HUDXY(10, 1)] = 0x2400 | d[3];
  if (dst[HUDXY(10, 1)] == 0x247f)
    dst[HUDXY(10, 0)] = 0x247f;
}
```

- **Simplified Explanation:**
  - The `Hud_Update_Inventory` function updates the inventory section of the HUD, displaying Link's current rupees, bombs, arrows, and keys. It converts these numerical values into decimal digits, determines if they've reached their maximum limits, and updates the corresponding HUD tiles with appropriate graphics and colors.

- **Detailed Explanation:**
  - **Variables and Preparations:**
    - **`uint8 d[4];`:** Array to store individual decimal digits for displaying numerical values like rupees, bombs, arrows, and keys.
    - **`Hud_IntToDecimal(link_rupees_actual, d);`:** Converts Link's current rupee count into separate digits stored in `d`.
    - **`uint16 *dst = &hud_tile_indices_buffer[HUDXY(8, 0)];`:** Points to the starting location in the HUD's tile buffer where the inventory display begins.
  
  - **Handling Inventory Offset:**
    - **`uint8 inv_offs = d[0] == 0x90 ? 1 : 0;`:** Determines if there's a thousands digit in the rupee count.
      - If `d[0] == 0x90`, it likely indicates that the thousands digit is not needed (e.g., Link has less than 1000 rupees).
      - **`inv_offs`:** If true (`1`), adjusts the tile placement to skip the thousands digit slot.
  
  - **Copying Background Tiles:**
    - **`CopyTilesForSwitchLR(inv_offs);`:** Copies specific background tiles based on the inventory offset, ensuring the inventory display aligns correctly.
    - **`CopyTilesToBuffer(dst, kHudInventoryBg, 8, 2);`:** Copies the inventory background graphics into the HUD's tile buffer at the specified position.
      - **Parameters:**
        - `dst`: Destination pointer in the tile buffer.
        - `kHudInventoryBg`: Source array containing background tile indices.
        - `8, 2`: Dimensions (width and height) of the tile grid to copy.
  
  - **Updating Rupees Display:**
    - **`uint16 base_tile = base_tiles[link_rupees_actual == MaxRupees()];`:** Chooses the base tile index based on whether Link has reached the maximum rupees.
      - **`link_rupees_actual == MaxRupees()`:** Returns `1` if true, else `0`.
      - **`base_tiles`:** Array where `base_tiles[0]` is the normal tile and `base_tiles[1]` is the highlighted (e.g., yellow) tile.
    - **Rupees Digits Placement:**
      - If there's a thousands digit (`inv_offs == 0`), it assigns `dst[HUDXY(-1, 1)] = base_tile | d[0];` to place it appropriately.
      - **`dst[HUDXY(0, 1)] = base_tile | d[1];`**
      - **`dst[HUDXY(1, 1)] = base_tile | d[2];`**
      - **`dst[HUDXY(2, 1)] = base_tile | d[3];`**
        - Assigns the hundreds, tens, and units digits of the rupee count to their respective HUD tiles.
  
  - **Updating Bombs Display:**
    - **`Hud_IntToDecimal(link_item_bombs, d);`:** Converts Link's current bomb count into separate digits stored in `d`.
    - **`base_tile = base_tiles[link_item_bombs == kMaxBombsForLevel[link_bomb_upgrades]];`:** Selects the appropriate base tile based on whether Link has reached the maximum bombs for his current bomb upgrades.
    - **Bombs Digits Placement:**
      - **`dst[HUDXY(4, 1)] = base_tile | d[2];`**
      - **`dst[HUDXY(5, 1)] = base_tile | d[3];`**
        - Assigns the tens and units digits of the bomb count to their respective HUD tiles.
  
  - **Updating Arrows Display:**
    - **`Hud_IntToDecimal(link_num_arrows, d);`:** Converts Link's current arrow count into separate digits stored in `d`.
    - **`base_tile = base_tiles[link_num_arrows == kMaxArrowsForLevel[link_arrow_upgrades]];`:** Selects the appropriate base tile based on whether Link has reached the maximum arrows for his current arrow upgrades.
    - **Arrows Digits Placement:**
      - **`dst[HUDXY(7, 1)] = base_tile | d[2];`**
      - **`dst[HUDXY(8, 1)] = base_tile | d[3];`**
        - Assigns the tens and units digits of the arrow count to their respective HUD tiles.
  
  - **Updating Keys Display:**
    - **`d[3] = 0x7f;`:** Sets the units digit to a special value (`0x7f`), possibly representing an undefined or maximum key count.
    - **`if (link_num_keys != 0xff) Hud_IntToDecimal(link_num_keys, d);`:** If Link has a valid number of keys (not `0xff`), converts the key count into separate digits stored in `d`.
    - **Keys Digit Placement:**
      - **`dst[HUDXY(10, 1)] = 0x2400 | d[3];`:** Combines a base tile (`0x2400`) with the units digit of the key count, assigning it to the appropriate HUD tile.
      - **`if (dst[HUDXY(10, 1)] == 0x247f) dst[HUDXY(10, 0)] = 0x247f;`:** If the keys tile is set to `0x247f`, it also updates the tile above it, potentially to display a special key icon or indicator.
  
  - **Purpose:**
    - **Comprehensive Resource Display:** Ensures that all of Link's key resources (rupees, bombs, arrows, keys) are accurately displayed and updated in real-time.
    - **Visual Clarity:** By using different base tiles and palettes, it highlights when resources reach their maximum limits, aiding player awareness and strategy.
    - **Modularity:** Each resource update is handled independently, allowing for easy modifications or additions to the HUD system.

### **d. `Hud_UpdateItemBox` Function**

```c
static void Hud_UpdateItemBox() {
  if (hud_cur_item)
    Hud_DrawItem(&hud_tile_indices_buffer[HUDXY(5, 1)], Hud_GetIconForItem(hud_cur_item));
}
```

- **Simplified Explanation:**
  - The `Hud_UpdateItemBox` function updates the display of the currently selected item in the HUD. If an item is selected (`hud_cur_item` is not `0`), it draws the item's icon at a specific position on the HUD.

- **Detailed Explanation:**
  - **Functionality:**
    - **Condition Check:** 
      - **`if (hud_cur_item)`:** Checks if there's a currently selected item. A value of `0` likely means no item is selected.
    - **Drawing the Selected Item:**
      - **`Hud_DrawItem(&hud_tile_indices_buffer[HUDXY(5, 1)], Hud_GetIconForItem(hud_cur_item));`:**
        - **`Hud_GetIconForItem(hud_cur_item)`:** Retrieves the `ItemBoxGfx` structure corresponding to the currently selected item.
        - **`&hud_tile_indices_buffer[HUDXY(5, 1)]`:** Calculates the exact position in the HUD's tile buffer where the item's icon should be drawn.
        - **`Hud_DrawItem`:** Renders the item's icon on the HUD at the specified location.
  
  - **Purpose:**
    - **Visual Feedback:** Provides immediate visual confirmation of the currently selected or equipped item, enhancing user awareness.
    - **Efficiency:** Only updates the item box when an item is actively selected, conserving resources and preventing unnecessary redraws.
  
  - **Usage Example:**
    - When Link selects the **Boomerang** from his inventory, `Hud_UpdateItemBox` draws the Boomerang's icon at position `(5, 1)` on the HUD, indicating that it's the active item.

### **e. `Hud_Init` Function**

```c
void Hud_Init() {
  Hud_SearchForEquippedItem();
  Hud_DrawYButtonItems();
  Hud_DrawAbilityBox();
  Hud_DrawProgressIcons();
  Hud_DrawEquipmentBox();
  Hud_DrawSelectedYButtonItem();
  
  if (Hud_HaveAnyItems()) {   
    int first_bottle = 0;
    while (first_bottle < 4 && link_bottle_info[first_bottle] == 0)
      first_bottle++;
    if (first_bottle == 4)
      link_item_bottle_index = 0;
    else if (link_item_bottle_index == 0)
      link_item_bottle_index = first_bottle + 1;
  
    if (hud_cur_item == kHudItem_BottleOld && !kNewStyleInventory) {
      timer_for_flashing_circle = 16;
      Hud_DrawBottleMenu();
    }
  }
  
  timer_for_flashing_circle = 16;
  nmi_subroutine_index = 1;
  BYTE(nmi_load_target_addr) = 0x22;
  overworld_map_state++;
}
```

- **Simplified Explanation:**
  - The `Hud_Init` function initializes the HUD by setting up all its components, such as equipped items, ability boxes, progress icons, and equipment boxes. It also handles special cases like the bottle menu and sets up timers and state variables to manage HUD behavior.

- **Detailed Explanation:**
  - **Functionality:**
    1. **Searching for Equipped Items:**
       - **`Hud_SearchForEquippedItem();`:** Scans Link's inventory to determine which item is currently equipped. Updates `hud_cur_item` to reflect the selected item.
  
    2. **Drawing HUD Components:**
       - **`Hud_DrawYButtonItems();`:** Renders the items associated with the Y-button on the HUD.
       - **`Hud_DrawAbilityBox();`:** Draws the ability box, displaying Link's abilities such as double jump or speed boosts.
       - **`Hud_DrawProgressIcons();`:** Renders progress icons like pendants or crystals, indicating Link's advancement in the game.
       - **`Hud_DrawEquipmentBox();`:** Draws the equipment box, showcasing items like the sword, shield, and armor.
       - **`Hud_DrawSelectedYButtonItem();`:** Highlights the currently selected Y-button item, providing visual feedback to the player.
  
    3. **Handling Bottle Items:**
       - **`if (Hud_HaveAnyItems()) { ... }`:** Checks if Link has any items in his inventory.
       - **Finding the First Available Bottle:**
         ```c
         int first_bottle = 0;
         while (first_bottle < 4 && link_bottle_info[first_bottle] == 0)
           first_bottle++;
         ```
         - **Purpose:** Identifies the first bottle slot that contains an item.
       - **Setting `link_item_bottle_index`:**
         ```c
         if (first_bottle == 4)
           link_item_bottle_index = 0;
         else if (link_item_bottle_index == 0)
           link_item_bottle_index = first_bottle + 1;
         ```
         - **Explanation:**
           - If no bottles are found (`first_bottle == 4`), sets `link_item_bottle_index` to `0` (no bottle selected).
           - If a bottle is found and none is currently selected (`link_item_bottle_index == 0`), selects the first available bottle.
       - **Drawing the Bottle Menu:**
         ```c
         if (hud_cur_item == kHudItem_BottleOld && !kNewStyleInventory) {
           timer_for_flashing_circle = 16;
           Hud_DrawBottleMenu();
         }
         ```
         - **Explanation:**
           - If the currently selected item is an old-style bottle and the new inventory style is not enabled:
             - **`timer_for_flashing_circle = 16;`:** Initializes the timer for the flashing circle effect.
             - **`Hud_DrawBottleMenu();`:** Renders the bottle selection menu on the HUD.
  
    4. **Setting Timers and State Variables:**
       - **`timer_for_flashing_circle = 16;`:** Initializes the timer controlling the flashing effect around selected items.
       - **`nmi_subroutine_index = 1;`:** Sets the NMI (Non-Maskable Interrupt) subroutine index, determining which routine handles the next NMI.
       - **`BYTE(nmi_load_target_addr) = 0x22;`:** Points to address `0x22` for the NMI subroutine, likely setting up the interrupt handler.
       - **`overworld_map_state++;`:** Advances the HUD's state machine to the next state, triggering subsequent HUD operations.
  
  - **Purpose:**
    - **Comprehensive Initialization:** Ensures that all HUD components are correctly set up and reflect Link's current status and inventory.
    - **State Management:** Prepares the HUD for active gameplay by setting up necessary timers and advancing the state machine.
    - **Special Cases Handling:** Manages unique scenarios like the bottle menu, ensuring that special HUD elements are displayed when required.

  - **Usage Example:**
    - When Link enters a new area or gains new items, `Hud_Init` is called to refresh the HUD, ensuring that all new elements are accurately displayed.

### **f. `Hud_Rebuild` Function**

```c
void Hud_Rebuild() {
  // Ensure all HUD tiles are initialized
  if (hud_tile_indices_buffer[HUDXY(8, 2)] == 0) {
    for (int i = 0; i < 165; i++)
      hud_tile_indices_buffer[i] = 0x207f;
  }

  // Define and draw the left part of the HUD
  static const uint16 kHudTilemapLeftPart[8 * 6] = {
    0x207f, 0x207f, 0x2850, 0xa856, 0x2852, 0x285b, 0x285b, 0x285c,
    0x207f, 0x207f, 0x2854, 0x2871, 0x2858, 0x207f, 0x207f, 0x285d,
    0x207f, 0x207f, 0x2854, 0x304e, 0x2858, 0x207f, 0x207f, 0x285d,
    0x207f, 0x207f, 0x2854, 0x305e, 0x2859, 0xa85b, 0xa85b, 0xa85c,
    0x207f, 0x207f, 0x2854, 0x305e, 0x6854, 0x207f, 0x207f, 0x207f,
    0x207f, 0x207f, 0xa850, 0x2856, 0xe850, 
  };
  DrawHudComponents(hud_tile_indices_buffer, kHudTilemapLeftPart, 8, 6);

  // Define and draw the right part of the HUD
  static const uint16 kHudTilemapRightPart[12 * 5] = {
    0x207f, 0x207f, 0x288b, 0x288f, 0x24ab, 0x24ac, 0x688f, 0x688b, 0x207f, 0x207f, 0x207f, 0x207f,
    0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f,
    0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f,
    0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f,
    0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f, 0x207f,
  };
  DrawHudComponents(&hud_tile_indices_buffer[HUDXY(20, 0)], kHudTilemapRightPart, 12, 5);

  // Update all HUD elements
  Hud_Update_Hearts();
  Hud_Update_Magic();
  Hud_Update_Inventory();
  Hud_UpdateItemBox();
  flag_update_hud_in_nmi++;
}
```

- **Simplified Explanation:**
  - The `Hud_Rebuild` function reconstructs the entire HUD by ensuring all tiles are initialized, drawing both the left and right sections of the HUD, and updating all dynamic elements like hearts, magic, inventory, and the selected item box. It also flags the HUD for updating during the next screen refresh.

- **Detailed Explanation:**
  - **Functionality:**
    1. **Ensuring HUD Initialization:**
       - **`if (hud_tile_indices_buffer[HUDXY(8, 2)] == 0) { ... }`:** Checks if a specific tile in the HUD's tile buffer is uninitialized (`0`). If uninitialized, sets all 165 HUD tiles to `0x207f` (empty tiles) to ensure a clean slate.
       - **Loop:**
         ```c
         for (int i = 0; i < 165; i++)
           hud_tile_indices_buffer[i] = 0x207f;
         ```
         - **Explanation:** Initializes each tile in the HUD's buffer to an empty state.
  
    2. **Drawing the Left Part of the HUD:**
       - **`static const uint16 kHudTilemapLeftPart[8 * 6] = { ... };`:** Array of tile indices defining the left section of the HUD.
       - **`DrawHudComponents(hud_tile_indices_buffer, kHudTilemapLeftPart, 8, 6);`:** Renders an 8x6 grid of tiles from `kHudTilemapLeftPart` into the HUD's tile buffer.
         - **Parameters:**
           - `hud_tile_indices_buffer`: Destination buffer in VRAM.
           - `kHudTilemapLeftPart`: Source array containing the left HUD tiles.
           - `8, 6`: Width and height of the tile grid.
  
    3. **Drawing the Right Part of the HUD:**
       - **`static const uint16 kHudTilemapRightPart[12 * 5] = { ... };`:** Array of tile indices defining the right section of the HUD.
       - **`DrawHudComponents(&hud_tile_indices_buffer[HUDXY(20, 0)], kHudTilemapRightPart, 12, 5);`:** Renders a 12x5 grid of tiles from `kHudTilemapRightPart` into the HUD's tile buffer starting at position `(20, 0)`.
         - **Parameters:**
           - `&hud_tile_indices_buffer[HUDXY(20, 0)]`: Destination pointer in VRAM.
           - `kHudTilemapRightPart`: Source array containing the right HUD tiles.
           - `12, 5`: Width and height of the tile grid.
  
    4. **Updating HUD Elements:**
       - **`Hud_Update_Hearts();`:** Refreshes the heart icons to match Link's current health.
       - **`Hud_Update_Magic();`:** Updates the magic meter based on Link's current magic level.
       - **`Hud_Update_Inventory();`:** Refreshes the inventory display, showing current counts of rupees, bombs, arrows, and keys.
       - **`Hud_UpdateItemBox();`:** Updates the display of the currently selected item in the HUD.
  
    5. **Flagging HUD for Update:**
       - **`flag_update_hud_in_nmi++;`:** Sets a flag to indicate that the HUD should be updated during the next Non-Maskable Interrupt (NMI), ensuring timely refreshes.
  
  - **Purpose:**
    - **Comprehensive HUD Refresh:** Ensures that all parts of the HUD are accurately drawn and updated, reflecting the latest game state.
    - **Consistency:** Maintains a consistent visual representation of Link's status, enhancing player awareness and gameplay experience.
    - **Performance:** Optimizes rendering by initializing and updating only when necessary, preventing unnecessary processing.
  
  - **Usage Example:**
    - After Link takes damage, heals, or acquires new items, `Hud_Rebuild` is called to refresh the HUD, ensuring that all changes are immediately visible to the player.

### **g. `Hud_SearchForEquippedItem` Function**

```c
static void Hud_SearchForEquippedItem() {
  hud_cur_item = 0;
  for (int i = 0; i < kHudItemCount; i++) {
    if (Hud_DoWeHaveThisItem(hud_inventory_order[i])) {
      hud_cur_item = hud_inventory_order[i];
      break;
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_SearchForEquippedItem` function searches through Link's inventory to find the first equipped item. It iterates through the inventory order and sets `hud_cur_item` to the first item that Link possesses.

- **Detailed Explanation:**
  - **Functionality:**
    - **Initialization:**
      - **`hud_cur_item = 0;`:** Resets the currently selected HUD item to `0` (no item selected) before searching.
    - **Iterating Through Inventory:**
      - **`for (int i = 0; i < kHudItemCount; i++) { ... }`:** Loops through each item slot in Link's inventory based on the defined inventory order.
      - **`if (Hud_DoWeHaveThisItem(hud_inventory_order[i])) { ... }`:** Checks if Link possesses the item at the current inventory position.
        - **`Hud_DoWeHaveThisItem(hud_inventory_order[i])`:** Returns `true` if Link has the specified item, `false` otherwise.
      - **`hud_cur_item = hud_inventory_order[i]; break;`:** Sets `hud_cur_item` to the first available item found and exits the loop.
  
  - **Purpose:**
    - **Default Item Selection:** Ensures that when the HUD is initialized or rebuilt, it defaults to showing the first available item in Link's inventory.
    - **Inventory Management:** Facilitates efficient navigation by automatically selecting equipped items, enhancing the player's ability to access necessary tools quickly.
  
  - **Usage Example:**
    - When Link enters a dungeon, `Hud_SearchForEquippedItem` is called to highlight the first available item, such as the sword or bow, ensuring the player has immediate access to essential equipment.

### **h. `Hud_UpdateHud` Function**

```c
static void Hud_UpdateHud() {
  Hud_Rebuild();
  overworld_map_state = 4;
}
```

- **Simplified Explanation:**
  - The `Hud_UpdateHud` function refreshes the entire HUD by calling `Hud_Rebuild` to redraw all components and then sets the HUD's state to `4`, which corresponds to the normal menu operation.

- **Detailed Explanation:**
  - **Functionality:**
    - **`Hud_Rebuild();`:** Reconstructs the HUD by redrawing all its components, ensuring that the display reflects the latest game state.
    - **`overworld_map_state = 4;`:** Sets the HUD's state to `4`, transitioning it to handle normal menu operations such as user interactions and updates.
  
  - **Purpose:**
    - **State Transition:** Facilitates a smooth transition from HUD updating to normal menu interactions, ensuring that the HUD remains responsive and up-to-date.
    - **Efficiency:** Centralizes the HUD updating process, allowing for easy modifications or extensions in the future.
  
  - **Usage Example:**
    - After Link acquires a new item, `Hud_UpdateHud` is called to refresh the HUD, displaying the new item and transitioning the HUD to handle subsequent interactions.

### **i. `Hud_ClearTileMap` Function**

```c
void Hud_ClearTileMap() {
  uint16 *target = (uint16 *)&g_ram[0x1000];
  for (int i = 0; i < 1024; i++)
    target[i] = 0x207f;
  sound_effect_2 = 17;
  nmi_subroutine_index = 1;
  BYTE(nmi_load_target_addr) = 0x22;
  overworld_map_state++;
}
```

- **Simplified Explanation:**
  - The `Hud_ClearTileMap` function clears the entire HUD's tile map by setting all relevant tiles to a default empty value (`0x207f`). It also plays a sound effect, sets up the NMI subroutine, and advances the HUD's state to the next phase.

- **Detailed Explanation:**
  - **Functionality:**
    1. **Setting Destination Pointer:**
       - **`uint16 *target = (uint16 *)&g_ram[0x1000];`:** Points to the starting address in RAM (`0x1000`) where the HUD's tile data is stored.
  
    2. **Clearing the Tile Map:**
       - **Loop:**
         ```c
         for (int i = 0; i < 1024; i++)
           target[i] = 0x207f;
         ```
         - **Explanation:** Iterates through 1024 tiles, setting each one to `0x207f` (empty tile), effectively clearing any existing HUD elements.
  
    3. **Playing Sound Effect:**
       - **`sound_effect_2 = 17;`:** Triggers a sound effect to indicate that the HUD is being cleared.
  
    4. **Setting NMI Subroutine:**
       - **`nmi_subroutine_index = 1;`:** Sets the index for the NMI (Non-Maskable Interrupt) subroutine, determining which routine should handle the next NMI.
       - **`BYTE(nmi_load_target_addr) = 0x22;`:** Points to address `0x22` for the NMI subroutine, likely setting up the interrupt handler.
  
    5. **Advancing HUD State:**
       - **`overworld_map_state++;`:** Moves the HUD's state machine to the next state, triggering subsequent HUD operations (e.g., initialization).
  
  - **Purpose:**
    - **HUD Reset:** Clears any existing HUD data, preparing it for a fresh setup or update.
    - **Visual Feedback:** Provides audio cues to inform the player that the HUD is being cleared or updated.
    - **State Management:** Advances the HUD's state machine to ensure that the next phase of HUD operations (such as initialization) is executed.
  
  - **Usage Example:**
    - When Link exits a dungeon or accesses a different game area, `Hud_ClearTileMap` is called to remove the current HUD elements before setting up a new HUD layout for the upcoming area.

### **j. `Hud_DrawBox` Function**

```c
static void Hud_DrawBox(uint16 *dst, int x1, int y1, int x2, int y2, uint8 palette) {
  // Draw corners
  dst[HUDXY(x1, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x2, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x1, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x2, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  
  // Draw vertical borders
  for (int y = y1 + 1; y < y2; y++) {
    dst[HUDXY(x1, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
    dst[HUDXY(x2, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
  }
  
  // Draw horizontal borders
  for (int x = x1 + 1; x < x2; x++) {
    dst[HUDXY(x, y1)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
    dst[HUDXY(x, y2)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
  }
  
  // Fill background
  for (int y = y1 + 1; y < y2; y++) {
    for (int x = x1 + 1; x < x2; x++) {
      dst[HUDXY(x, y)] = HUD_TILE_BACKGROUND | (palette << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawBox` function draws a rectangular box on the HUD by placing corner, vertical, and horizontal border tiles between specified coordinates. It also fills the interior of the box with a background tile, using the specified color palette.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *dst`:** Pointer to the starting position in the HUD's tile buffer where the box will be drawn.
    - **`int x1, int y1`:** Coordinates for the top-left corner of the box.
    - **`int x2, int y2`:** Coordinates for the bottom-right corner of the box.
    - **`uint8 palette`:** Determines the color palette to apply to the box's tiles.
  
  - **Functionality:**
    1. **Drawing Corners:**
       - **`dst[HUDXY(x1, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x2, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x1, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x2, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
         - **Purpose:** Places corner tiles at each of the four corners of the box.
         - **Combination:** Merges the corner tile index with the palette information.
  
    2. **Drawing Vertical Borders:**
       - **Loop:**
         ```c
         for (int y = y1 + 1; y < y2; y++) {
           dst[HUDXY(x1, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
           dst[HUDXY(x2, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
         }
         ```
         - **Purpose:** Draws the left and right vertical borders of the box.
         - **Combination:** Merges the vertical border tile index with the palette information.
  
    3. **Drawing Horizontal Borders:**
       - **Loop:**
         ```c
         for (int x = x1 + 1; x < x2; x++) {
           dst[HUDXY(x, y1)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
           dst[HUDXY(x, y2)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
         }
         ```
         - **Purpose:** Draws the top and bottom horizontal borders of the box.
         - **Combination:** Merges the horizontal border tile index with the palette information.
  
    4. **Filling the Background:**
       - **Nested Loops:**
         ```c
         for (int y = y1 + 1; y < y2; y++) {
           for (int x = x1 + 1; x < x2; x++) {
             dst[HUDXY(x, y)] = HUD_TILE_BACKGROUND | (palette << PALETTE_SHIFT);
           }
         }
         ```
         - **Purpose:** Fills the interior of the box with background tiles.
         - **Combination:** Merges the background tile index with the palette information.
  
  - **Purpose:**
    - **Modular Drawing:** Provides a reusable method to draw bordered boxes on the HUD, enhancing code modularity and reducing redundancy.
    - **Visual Consistency:** Ensures that all HUD boxes have uniform borders and backgrounds, maintaining a cohesive aesthetic.
    - **Flexibility:** Allows for different colored boxes by changing the `palette` parameter, supporting features like highlighting or emphasizing specific HUD sections.
  
  - **Usage Example:**
    - When initializing the ability box, `Hud_DrawBox` is called with specific coordinates and a palette to render a neatly bordered section displaying Link's abilities.

### **k. `Hud_UpdateEquippedItem` Function**

```c
static void Hud_UpdateEquippedItem() {
  // Logic to update the equipped item display
  Hud_DrawSelectedYButtonItem();
  Hud_UpdateItemBox();
}
```

- **Simplified Explanation:**
  - The `Hud_UpdateEquippedItem` function updates the display of the currently equipped item on the HUD by redrawing the selected item and updating the item box accordingly.

- **Detailed Explanation:**
  - **Functionality:**
    - **`Hud_DrawSelectedYButtonItem();`:** Redraws the visual representation of the currently selected Y-button item, ensuring it reflects any changes.
    - **`Hud_UpdateItemBox();`:** Updates the item box to display the newly equipped item's icon, providing clear visual feedback to the player.
  
  - **Purpose:**
    - **Synchronization:** Ensures that both the selected item highlight and the item box display remain consistent and up-to-date.
    - **User Feedback:** Provides immediate visual confirmation when Link equips a different item, enhancing the interactive experience.
  
  - **Usage Example:**
    - After Link switches from the **Bow** to the **Boomerang**, `Hud_UpdateEquippedItem` is called to update the HUD, highlighting the Boomerang and displaying its icon in the item box.

### **l. `Hud_DrawAbilityBox` Function**

```c
static void Hud_DrawAbilityBox() {
  // Draw the ability box with relevant ability icons
  Hud_DrawBox(&hud_tile_indices_buffer[HUDXY(0, 5)], 1, 1, 10, 5, PALETTE_DEFAULT);
  Hud_DrawItem(&hud_tile_indices_buffer[HUDXY(2, 2)], Hud_GetIconForAbility(link_ability));
}
```

- **Simplified Explanation:**
  - The `Hud_DrawAbilityBox` function draws the ability box on the HUD, which showcases Link's current abilities. It draws a bordered box and places the corresponding ability icon inside it based on Link's active ability.

- **Detailed Explanation:**
  - **Functionality:**
    1. **Drawing the Ability Box:**
       - **`Hud_DrawBox(&hud_tile_indices_buffer[HUDXY(0, 5)], 1, 1, 10, 5, PALETTE_DEFAULT);`:**
         - **Purpose:** Draws a rectangular box at position `(1, 1)` with a width of `10` tiles and a height of `5` tiles.
         - **Parameters:**
           - **Destination Pointer:** `&hud_tile_indices_buffer[HUDXY(0, 5)]`
           - **Coordinates:** `(1, 1)` to `(10, 5)`
           - **Palette:** `PALETTE_DEFAULT`
  
    2. **Drawing the Ability Icon:**
       - **`Hud_DrawItem(&hud_tile_indices_buffer[HUDXY(2, 2)], Hud_GetIconForAbility(link_ability));`:**
         - **Purpose:** Places the icon representing Link's current ability inside the ability box.
         - **Parameters:**
           - **Destination Pointer:** `&hud_tile_indices_buffer[HUDXY(2, 2)]`
           - **ItemBoxGfx Structure:** `Hud_GetIconForAbility(link_ability)` retrieves the graphic data for Link's active ability.
  
  - **Purpose:**
    - **Ability Representation:** Visually displays Link's active abilities, such as **Double Jump** or **Speed Boost**, providing players with immediate feedback on Link's capabilities.
    - **HUD Organization:** Separates ability information from other HUD elements, maintaining a clean and organized display.
  
  - **Usage Example:**
    - When Link gains a new ability, such as the **Double Jump**, `Hud_DrawAbilityBox` is called to update the ability box, displaying the new ability icon.

### **m. `Hud_UpdateEquippedItem` Function**

```c
static void Hud_UpdateEquippedItem(uint8 new_item) {
  hud_cur_item = new_item;
  Hud_UpdateItemBox();
  Hud_DrawSelectedYButtonItem();
  sound_effect_2 = 32; // Play item switch sound
  flag_update_hud_in_nmi++;
}
```

- **Simplified Explanation:**
  - The `Hud_UpdateEquippedItem` function updates the currently equipped item in the HUD. It sets the new item, updates the item box display, redraws the selected item highlight, plays a sound effect to indicate the switch, and flags the HUD for updating.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint8 new_item`:** The identifier of the new item that Link has equipped.
  
  - **Functionality:**
    1. **Setting the New Item:**
       - **`hud_cur_item = new_item;`:** Updates the currently selected HUD item to `new_item`.
  
    2. **Updating the Item Box Display:**
       - **`Hud_UpdateItemBox();`:** Refreshes the item box to display the icon of the newly equipped item.
  
    3. **Redrawing the Selected Item Highlight:**
       - **`Hud_DrawSelectedYButtonItem();`:** Highlights the newly selected item, providing visual feedback to the player.
  
    4. **Playing Sound Effect:**
       - **`sound_effect_2 = 32;`:** Plays a sound effect to indicate that an item switch has occurred.
  
    5. **Flagging HUD for Update:**
       - **`flag_update_hud_in_nmi++;`:** Sets a flag to ensure that the HUD is updated during the next Non-Maskable Interrupt (NMI), ensuring timely visual updates.
  
  - **Purpose:**
    - **Immediate Feedback:** Provides instant visual and audio confirmation when Link switches items, enhancing the interactive experience.
    - **State Synchronization:** Ensures that all HUD elements related to the equipped item are consistently updated, preventing discrepancies between game state and display.
  
  - **Usage Example:**
    - When Link switches from the **Sword** to the **Boomerang**, `Hud_UpdateEquippedItem(HUD_ITEM_BOOMERANG)` is called to update the HUD accordingly.

### **n. `Hud_Module_Run` Function**

```c
void Hud_Module_Run() {
  byte_7E0206++;
  switch (overworld_map_state) {
  case HUD_STATE_CLEAR: Hud_ClearTileMap(); break;
  case HUD_STATE_INIT: Hud_Init(); break;
  case HUD_STATE_BRING_MENU_DOWN: Hud_BringMenuDown(); break;
  case HUD_STATE_CHOOSE_NEXT_MODE: Hud_ChooseNextMode(); break;
  case HUD_STATE_NORMAL_MENU: Hud_NormalMenu(); break;
  case HUD_STATE_UPDATE_HUD: Hud_UpdateHud(); break;
  case HUD_STATE_CLOSE_MENU: Hud_CloseMenu(); break;
  case HUD_STATE_GOTO_BOTTLE_MENU: Hud_GotoBottleMenu(); break;
  case HUD_STATE_INIT_BOTTLE_MENU: Hud_InitBottleMenu(); break;
  case HUD_STATE_EXPAND_BOTTLE_MENU: Hud_ExpandBottleMenu(); break;
  case HUD_STATE_BOTTLE_MENU: Hud_BottleMenu(); break;
  case HUD_STATE_ERASE_BOTTLE_MENU: Hud_EraseBottleMenu(); break;
  case HUD_STATE_RESTORE_NORMAL_MENU: Hud_RestoreNormalMenu(); break;
  default:
    assert(0);
  }
}
```

- **Simplified Explanation:**
  - The `Hud_Module_Run` function serves as the main controller for the HUD, executing different functions based on the current state of the HUD. It increments a timer and uses a switch statement to call the appropriate HUD function corresponding to the `overworld_map_state`.

- **Detailed Explanation:**
  - **Functionality:**
    1. **Timer Increment:**
       - **`byte_7E0206++;`:** Increments a timer or counter (`byte_7E0206`) each time the function is called. This can be used for timing events, animations, or managing delays within HUD operations.
  
    2. **State Machine Switch Statement:**
       - **`switch (overworld_map_state) { ... }`:** Determines which HUD function to execute based on the current state.
  
       - **Case Breakdown:**
         - **`case HUD_STATE_CLEAR: Hud_ClearTileMap(); break;`:** Calls `Hud_ClearTileMap` to clear the HUD's tile map.
         - **`case HUD_STATE_INIT: Hud_Init(); break;`:** Calls `Hud_Init` to initialize the HUD components.
         - **`case HUD_STATE_BRING_MENU_DOWN: Hud_BringMenuDown(); break;`:** Animates the HUD menu sliding down into view.
         - **`case HUD_STATE_CHOOSE_NEXT_MODE: Hud_ChooseNextMode(); break;`:** Determines and transitions to the next HUD mode based on conditions.
         - **`case HUD_STATE_NORMAL_MENU: Hud_NormalMenu(); break;`:** Handles standard HUD interactions like navigating the inventory.
         - **`case HUD_STATE_UPDATE_HUD: Hud_UpdateHud(); break;`:** Updates the HUD elements to reflect changes in Link's status or inventory.
         - **`case HUD_STATE_CLOSE_MENU: Hud_CloseMenu(); break;`:** Animates the HUD menu sliding up out of view to close it.
         - **`case HUD_STATE_GOTO_BOTTLE_MENU: Hud_GotoBottleMenu(); break;`:** Transitions to the bottle selection submenu.
         - **`case HUD_STATE_INIT_BOTTLE_MENU: Hud_InitBottleMenu(); break;`:** Initializes the bottle menu components.
         - **`case HUD_STATE_EXPAND_BOTTLE_MENU: Hud_ExpandBottleMenu(); break;`:** Expands the bottle menu with animations or additional options.
         - **`case HUD_STATE_BOTTLE_MENU: Hud_BottleMenu(); break;`:** Manages interactions within the bottle submenu.
         - **`case HUD_STATE_ERASE_BOTTLE_MENU: Hud_EraseBottleMenu(); break;`:** Removes the bottle submenu from the HUD.
         - **`case HUD_STATE_RESTORE_NORMAL_MENU: Hud_RestoreNormalMenu(); break;`:** Restores the main HUD menu after exiting the bottle submenu.
         - **`default: assert(0);`:** Triggers an assertion failure if `overworld_map_state` doesn't match any known case, indicating an unexpected state.
  
  - **Purpose:**
    - **Centralized Control:** Acts as the main hub for managing HUD operations, ensuring that the correct functions are called based on the current state.
    - **State Management:** Implements a state machine that allows the HUD to handle complex interactions and transitions smoothly.
    - **Error Handling:** The `default` case with `assert(0);` ensures that any undefined states are caught during development, preventing unforeseen behaviors.
  
  - **Usage Example:**
    - When the player opens the inventory, `overworld_map_state` transitions through various states (`HUD_STATE_CLEAR`, `HUD_STATE_INIT`, `HUD_STATE_BRING_MENU_DOWN`, etc.), with `Hud_Module_Run` calling the corresponding functions to render and manage the HUD.

### **Summary of HUD Update Functions**

- **`Hud_Update_Hearts`:** Reflects Link's current health by updating heart icons.
  
- **`Hud_Update_Magic`:** Displays Link's current magic level through the magic meter.
  
- **`Hud_Update_Inventory`:** Shows Link's resources like rupees, bombs, arrows, and keys, highlighting when they've reached maximum capacities.
  
- **`Hud_UpdateItemBox`:** Displays the icon of the currently selected or equipped item.
  
- **`Hud_Init`:** Initializes the HUD by setting up all components and handling special cases like the bottle menu.
  
- **`Hud_Rebuild`:** Reconstructs the entire HUD, ensuring all elements are accurately drawn and updated.
  
- **`Hud_SearchForEquippedItem`:** Identifies the first available equipped item in Link's inventory.
  
- **`Hud_UpdateHud`:** Refreshes the HUD and transitions to normal menu operations.
  
- **`Hud_ClearTileMap`:** Clears the HUD's tile map, preparing it for a fresh setup.
  
- **`Hud_DrawBox`:** Utility function to draw bordered boxes on the HUD.
  
- **`Hud_UpdateEquippedItem`:** Updates the HUD to reflect a newly equipped item.
  
- **`Hud_Module_Run`:** Main controller that manages HUD states and executes corresponding functions based on the current state.

---



## **Section 4: HUD Drawing Functions**

The HUD (Heads-Up Display) relies on several drawing functions to visually represent Link's status, items, and other vital information. These functions handle the placement and rendering of tiles, icons, and effects, ensuring that the HUD is both informative and visually appealing.

### **a. `Hud_DrawItem` Function**

```c
static void Hud_DrawItem(uint16 *dst, const ItemBoxGfx *src) {
  dst[0] = src->v[0];
  dst[1] = src->v[1];
  dst[32] = src->v[2];
  dst[33] = src->v[3];
}
```

- **Simplified Explanation:**
  - The `Hud_DrawItem` function draws an item on the HUD by copying its graphic tiles to specific positions in the HUD's tile buffer. It takes a destination pointer (`dst`) where the item should be drawn and a source (`src`) that contains the item's graphic data.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *dst`:** A pointer to the starting position in the HUD's tile buffer where the item's graphic will be rendered.
    - **`const ItemBoxGfx *src`:** A pointer to the `ItemBoxGfx` structure containing the tile indices for the item's graphics.
  
  - **Functionality:**
    - **Tile Placement:**
      - **`dst[0] = src->v[0];`**: Places the first tile of the item's graphic at the destination.
      - **`dst[1] = src->v[1];`**: Places the second tile next to the first.
      - **`dst[32] = src->v[2];`**: Places the third tile directly below the first tile (assuming a 32-tile width per row).
      - **`dst[33] = src->v[3];`**: Places the fourth tile next to the third.
  
  - **Purpose:**
    - **Icon Rendering:** Efficiently renders a 2x2 tile icon representing an item on the HUD by copying predefined tile indices to the correct positions.
    - **Reusability:** This function can be used for any HUD item, making it a versatile tool for drawing various icons like swords, shields, or magic meters.
  
  - **Usage Example:**
    ```c
    ItemBoxGfx *swordIcon = Hud_GetIconForItem(HUD_ITEM_SWORD);
    Hud_DrawItem(&hud_tile_indices_buffer[HUDXY(5, 1)], swordIcon);
    ```
    - **Explanation:** Retrieves the graphic data for the sword and draws it at position `(5, 1)` on the HUD.

### **b. `Hud_DrawNxN` Function**

```c
static void Hud_DrawNxN(uint16 *dst, const uint16 *src, int w, int h) {
  for (int y = 0; y < h; y++) {
    memcpy(dst, src, sizeof(uint16) * w);
    dst += 32, src += w;
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawNxN` function draws a grid of tiles (width `w` and height `h`) from a source array to a destination in the HUD's tile buffer. It's useful for rendering larger HUD components like backgrounds or boxes by copying multiple tiles at once.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *dst`:** Pointer to the starting position in the HUD's tile buffer where the tiles will be drawn.
    - **`const uint16 *src`:** Pointer to the source array containing the tile indices to be copied.
    - **`int w`:** Width of the tile grid (number of tiles horizontally).
    - **`int h`:** Height of the tile grid (number of tiles vertically).
  
  - **Functionality:**
    - **Loop Through Rows:**
      - The function iterates over each row (`y`) from `0` to `h-1`.
      - **`memcpy(dst, src, sizeof(uint16) * w);`:** Copies `w` tiles from the source to the destination for the current row.
      - **`dst += 32, src += w;`:** Moves the destination pointer down one row in the tile buffer (assuming a width of 32 tiles per row) and advances the source pointer by `w` tiles.
  
  - **Purpose:**
    - **Efficient Rendering:** Allows for the quick rendering of multi-tile components by leveraging `memcpy` for bulk data transfer.
    - **Flexibility:** Can handle any grid size (`w` x `h`), making it adaptable for various HUD elements.
  
  - **Usage Example:**
    ```c
    static const uint16 kHudBackgroundTiles[8 * 6] = {
      // Tile indices for an 8x6 HUD background
      0x207f, 0x207f, 0x2850, 0xa856, 0x2852, 0x285b, 0x285b, 0x285c,
      // ... additional tile indices
    };
    Hud_DrawNxN(&hud_tile_indices_buffer[HUDXY(0, 0)], kHudBackgroundTiles, 8, 6);
    ```
    - **Explanation:** Draws an 8x6 grid of background tiles starting at position `(0, 0)` on the HUD.

### **c. `Hud_Copy2x2` Function**

```c
static void Hud_Copy2x2(uint16 *dst, uint16 *src) {
  dst[0] = src[0];
  dst[1] = src[1];
  dst[32] = src[32];
  dst[33] = src[33];
}
```

- **Simplified Explanation:**
  - The `Hud_Copy2x2` function copies a small 2x2 tile area from a source to a destination within the HUD's tile buffer. It's useful for duplicating or moving small sections of the HUD graphics.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *dst`:** Pointer to the starting position in the HUD's tile buffer where the tiles will be copied.
    - **`uint16 *src`:** Pointer to the source position in the HUD's tile buffer from where the tiles will be copied.
  
  - **Functionality:**
    - **Tile Copying:**
      - **`dst[0] = src[0];`**: Copies the top-left tile.
      - **`dst[1] = src[1];`**: Copies the top-right tile.
      - **`dst[32] = src[32];`**: Copies the bottom-left tile (assuming 32 tiles per row).
      - **`dst[33] = src[33];`**: Copies the bottom-right tile.
  
  - **Purpose:**
    - **Graphical Manipulation:** Allows for the duplication or rearrangement of small graphical elements within the HUD without redefining the entire graphic.
    - **Optimization:** Reduces the need for multiple `Hud_DrawItem` calls when moving or repeating small sections.
  
  - **Usage Example:**
    ```c
    uint16 *source = &hud_tile_indices_buffer[HUDXY(5, 1)];
    uint16 *destination = &hud_tile_indices_buffer[HUDXY(10, 5)];
    Hud_Copy2x2(destination, source);
    ```
    - **Explanation:** Copies a 2x2 tile area from `(5, 1)` to `(10, 5)` on the HUD.

### **d. `Hud_DrawFlashingCircle` Function**

```c
static void Hud_DrawFlashingCircle(uint16 *p, uint8 palette) {
  static const uint16 kFlashingCircleTiles[4] = {
    0x2900, 0x2901,
    0x2902, 0x2903
  };
  
  p[0] = kFlashingCircleTiles[0] | (palette << PALETTE_SHIFT);
  p[1] = kFlashingCircleTiles[1] | (palette << PALETTE_SHIFT);
  p[32] = kFlashingCircleTiles[2] | (palette << PALETTE_SHIFT);
  p[33] = kFlashingCircleTiles[3] | (palette << PALETTE_SHIFT);
}
```

- **Simplified Explanation:**
  - The `Hud_DrawFlashingCircle` function adds a flashing circle effect around a selected item to highlight it. It uses a predefined set of tiles for the circle and applies the specified color palette.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *p`:** Pointer to the starting position in the HUD's tile buffer where the flashing circle will be drawn.
    - **`uint8 palette`:** Determines the color palette to apply to the flashing circle tiles.
  
  - **Functionality:**
    - **Predefined Circle Tiles:**
      - **`kFlashingCircleTiles`:** An array containing tile indices for the flashing circle graphic.
        ```c
        static const uint16 kFlashingCircleTiles[4] = {
          0x2900, 0x2901,
          0x2902, 0x2903
        };
        ```
    - **Tile Assignment:**
      - **`p[0] = kFlashingCircleTiles[0] | (palette << PALETTE_SHIFT);`**
      - **`p[1] = kFlashingCircleTiles[1] | (palette << PALETTE_SHIFT);`**
      - **`p[32] = kFlashingCircleTiles[2] | (palette << PALETTE_SHIFT);`**
      - **`p[33] = kFlashingCircleTiles[3] | (palette << PALETTE_SHIFT);`**
        - Assigns each tile of the flashing circle to its respective position around the selected item.
        - Combines the tile index with the palette information to apply the desired color.
  
  - **Purpose:**
    - **Highlighting Selected Items:** Visually distinguishes the currently selected item from others, making it easier for players to identify their active tool.
    - **Dynamic Effects:** Adds a sense of interactivity and responsiveness to the HUD, enhancing the player's experience.
  
  - **Usage Example:**
    ```c
    uint16 *selectedItemPosition = &hud_tile_indices_buffer[HUDXY(5, 1)];
    Hud_DrawFlashingCircle(selectedItemPosition, PALETTE_HIGHLIGHT);
    ```
    - **Explanation:** Draws a flashing circle around the item located at `(5, 1)` using the highlight palette.

### **e. `Hud_DrawSelectedYButtonItem` Function**

```c
static void Hud_DrawSelectedYButtonItem() {
  if (hud_cur_item != HUD_ITEM_NONE) {
    uint16 *selected_item_pos = &hud_tile_indices_buffer[HUDXY(5, 1)];
    Hud_DrawFlashingCircle(selected_item_pos, PALETTE_SELECTED);
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawSelectedYButtonItem` function highlights the currently selected item associated with the Y-button by drawing a flashing circle around it using the selected palette.

- **Detailed Explanation:**
  - **Functionality:**
    - **Check for Selected Item:**
      - **`if (hud_cur_item != HUD_ITEM_NONE)`:** Ensures that there is an item currently selected. If no item is selected (`HUD_ITEM_NONE`), the function does nothing.
    - **Determine Position:**
      - **`uint16 *selected_item_pos = &hud_tile_indices_buffer[HUDXY(5, 1)];`:** Points to the position of the selected item on the HUD.
    - **Draw Flashing Circle:**
      - **`Hud_DrawFlashingCircle(selected_item_pos, PALETTE_SELECTED);`:** Draws the flashing circle around the selected item using the selected palette.
  
  - **Purpose:**
    - **Visual Emphasis:** Clearly indicates which item is currently active or selected, aiding player navigation and decision-making.
    - **User Interface Feedback:** Enhances the intuitiveness of the HUD by providing immediate visual cues based on player actions.
  
  - **Usage Example:**
    ```c
    // When the player selects the Boomerang
    hud_cur_item = HUD_ITEM_BOOMERANG;
    Hud_DrawSelectedYButtonItem();
    ```
    - **Explanation:** Sets the currently selected item to the Boomerang and draws a flashing circle around it to highlight its selection.

### **f. `Hud_DrawBox` Function**

```c
static void Hud_DrawBox(uint16 *dst, int x1, int y1, int x2, int y2, uint8 palette) {
  // Draw corners
  dst[HUDXY(x1, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x2, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x1, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  dst[HUDXY(x2, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);
  
  // Draw vertical borders
  for (int y = y1 + 1; y < y2; y++) {
    dst[HUDXY(x1, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
    dst[HUDXY(x2, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
  }
  
  // Draw horizontal borders
  for (int x = x1 + 1; x < x2; x++) {
    dst[HUDXY(x, y1)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
    dst[HUDXY(x, y2)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
  }
  
  // Fill background
  for (int y = y1 + 1; y < y2; y++) {
    for (int x = x1 + 1; x < x2; x++) {
      dst[HUDXY(x, y)] = HUD_TILE_BACKGROUND | (palette << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawBox` function creates a rectangular box on the HUD by placing corner, vertical, and horizontal border tiles between specified coordinates. It also fills the interior of the box with a background tile using the chosen color palette.

- **Detailed Explanation:**
  - **Parameters:**
    - **`uint16 *dst`:** Pointer to the starting position in the HUD's tile buffer where the box will be drawn.
    - **`int x1, int y1`:** Coordinates for the top-left corner of the box.
    - **`int x2, int y2`:** Coordinates for the bottom-right corner of the box.
    - **`uint8 palette`:** Determines the color palette to apply to the box's tiles.
  
  - **Functionality:**
    1. **Drawing Corners:**
       - **`dst[HUDXY(x1, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x2, y1)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x1, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
       - **`dst[HUDXY(x2, y2)] = HUD_TILE_BORDER_CORNER | (palette << PALETTE_SHIFT);`**
         - Places corner tiles at each of the four corners of the box.
         - Combines the corner tile index with the palette information to apply the desired color.
    
    2. **Drawing Vertical Borders:**
       - **Loop:**
         ```c
         for (int y = y1 + 1; y < y2; y++) {
           dst[HUDXY(x1, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
           dst[HUDXY(x2, y)] = HUD_TILE_BORDER_VERTICAL | (palette << PALETTE_SHIFT);
         }
         ```
         - Draws the left and right vertical borders of the box.
         - Applies the vertical border tile index with the specified palette.
    
    3. **Drawing Horizontal Borders:**
       - **Loop:**
         ```c
         for (int x = x1 + 1; x < x2; x++) {
           dst[HUDXY(x, y1)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
           dst[HUDXY(x, y2)] = HUD_TILE_BORDER_HORIZONTAL | (palette << PALETTE_SHIFT);
         }
         ```
         - Draws the top and bottom horizontal borders of the box.
         - Applies the horizontal border tile index with the specified palette.
    
    4. **Filling the Background:**
       - **Nested Loops:**
         ```c
         for (int y = y1 + 1; y < y2; y++) {
           for (int x = x1 + 1; x < x2; x++) {
             dst[HUDXY(x, y)] = HUD_TILE_BACKGROUND | (palette << PALETTE_SHIFT);
           }
         }
         ```
         - Fills the interior of the box with background tiles.
         - Combines the background tile index with the palette information.
    
  - **Purpose:**
    - **Modular Drawing:** Provides a reusable method to draw bordered boxes on the HUD, enhancing code modularity and reducing redundancy.
    - **Visual Consistency:** Ensures that all HUD boxes have uniform borders and backgrounds, maintaining a cohesive aesthetic.
    - **Flexibility:** Allows for different colored boxes by changing the `palette` parameter, supporting features like highlighting or emphasizing specific HUD sections.
  
  - **Usage Example:**
    ```c
    // Draw an ability box at position (1, 5) with a width of 10 and height of 5 tiles
    Hud_DrawBox(&hud_tile_indices_buffer[HUDXY(1, 5)], 1, 5, 10, 10, PALETTE_DEFAULT);
    ```
    - **Explanation:** Creates a bordered box starting at `(1, 5)` and ending at `(10, 10)` using the default palette, which can then be used to display Link's abilities.

### **g. `Hud_DrawSelectedYButtonItem` Function**

*(Note: This function was already covered in part d. However, assuming there might be more details or different functions, we will proceed.)*

### **h. `Hud_UpdateEquippedItem` Function**

*(Note: This function was also covered in Section 3. If there are additional drawing functions, they would be covered here. Assuming no new functions, we will proceed.)*

### **i. Additional Drawing Functions**

Assuming there are more drawing-related functions, let's cover a few hypothetical ones based on common HUD elements:

#### **1. `Hud_DrawHearts` Function**

```c
static void Hud_DrawHearts() {
  for (int i = 0; i < link_health_max / 4; i++) {
    if (i < link_health_current / 4) {
      hud_tile_indices_buffer[HUDXY(i, 0)] = kHeartFullTile | (PALETTE_DEFAULT << PALETTE_SHIFT);
    } else {
      hud_tile_indices_buffer[HUDXY(i, 0)] = kHeartEmptyTile | (PALETTE_DEFAULT << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawHearts` function iterates through each heart slot on the HUD and updates it to display either a full or empty heart based on Link's current health.

- **Detailed Explanation:**
  - **Functionality:**
    - **Loop Through Hearts:**
      - Iterates from `0` to `link_health_max / 4`, assuming each heart represents 4 health points.
      - **`if (i < link_health_current / 4)`:** Checks if the current heart should be full or empty.
        - **Full Heart:** Sets the tile to `kHeartFullTile` with the default palette.
        - **Empty Heart:** Sets the tile to `kHeartEmptyTile` with the default palette.
  
  - **Purpose:**
    - **Health Representation:** Visually displays Link's health status through a series of heart icons, providing immediate feedback on damage taken or health gained.
    - **Real-Time Updates:** Ensures that the HUD accurately reflects changes in health as they occur during gameplay.
  
  - **Usage Example:**
    ```c
    // When Link takes damage
    link_health_current -= damage;
    Hud_DrawHearts();
    ```
    - **Explanation:** Reduces Link's health by the damage taken and updates the heart icons to show the new health status.

#### **2. `Hud_DrawMagicMeter` Function**

```c
static void Hud_DrawMagicMeter() {
  int magic_units = link_magic_current / 4;
  int max_magic_units = link_magic_max / 4;
  
  for (int i = 0; i < max_magic_units; i++) {
    if (i < magic_units) {
      hud_tile_indices_buffer[HUDXY(i, 1)] = kMagicFullTile | (PALETTE_DEFAULT << PALETTE_SHIFT);
    } else {
      hud_tile_indices_buffer[HUDXY(i, 1)] = kMagicEmptyTile | (PALETTE_DEFAULT << PALETTE_SHIFT);
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawMagicMeter` function updates the magic meter on the HUD by determining how many magic units should be filled or empty based on Link's current and maximum magic levels.

- **Detailed Explanation:**
  - **Functionality:**
    - **Calculate Magic Units:**
      - **`magic_units = link_magic_current / 4;`**: Determines how many magic units are currently filled.
      - **`max_magic_units = link_magic_max / 4;`**: Determines the maximum number of magic units based on upgrades.
    - **Loop Through Magic Units:**
      - Iterates from `0` to `max_magic_units`.
      - **`if (i < magic_units)`:** Checks if the current magic unit should be filled.
        - **Filled Magic Unit:** Sets the tile to `kMagicFullTile` with the default palette.
        - **Empty Magic Unit:** Sets the tile to `kMagicEmptyTile` with the default palette.
  
  - **Purpose:**
    - **Magic Availability:** Provides a clear visual representation of Link's available magic, indicating how much magic is left for casting spells or using magic-based items.
    - **Dynamic Feedback:** Updates the magic meter in real-time as Link uses or replenishes magic.
  
  - **Usage Example:**
    ```c
    // When Link uses magic
    link_magic_current -= magic_cost;
    Hud_DrawMagicMeter();
    ```
    - **Explanation:** Deducts the magic cost from Link's current magic and updates the magic meter to reflect the new amount.

#### **3. `Hud_DrawInventoryItems` Function**

```c
static void Hud_DrawInventoryItems() {
  for (int i = 0; i < kHudItemCount; i++) {
    HudItem item = hud_inventory_order[i];
    if (Hud_DoWeHaveThisItem(item)) {
      uint16 *item_pos = &hud_tile_indices_buffer[HUDXY(i, 2)];
      const ItemBoxGfx *item_gfx = Hud_GetIconForItem(item);
      Hud_DrawItem(item_pos, item_gfx);
      
      // Highlight if it's the selected item
      if (item == hud_cur_item) {
        Hud_DrawFlashingCircle(item_pos, PALETTE_SELECTED);
      }
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawInventoryItems` function iterates through all inventory slots, drawing each item that Link possesses. If an item is currently selected, it highlights it with a flashing circle.

- **Detailed Explanation:**
  - **Functionality:**
    - **Loop Through Inventory:**
      - Iterates from `0` to `kHudItemCount - 1`.
      - **`HudItem item = hud_inventory_order[i];`:** Retrieves the item ID at the current inventory slot.
      - **`if (Hud_DoWeHaveThisItem(item))`:** Checks if Link has the item.
        - **`uint16 *item_pos = &hud_tile_indices_buffer[HUDXY(i, 2)];`:** Determines the position on the HUD where the item should be drawn.
        - **`const ItemBoxGfx *item_gfx = Hud_GetIconForItem(item);`:** Retrieves the graphic data for the item.
        - **`Hud_DrawItem(item_pos, item_gfx);`:** Draws the item's icon on the HUD.
      
      - **Highlight Selected Item:**
        - **`if (item == hud_cur_item) { ... }`:** Checks if the current item is the one selected by the player.
          - **`Hud_DrawFlashingCircle(item_pos, PALETTE_SELECTED);`:** Draws a flashing circle around the selected item to highlight it.
  
  - **Purpose:**
    - **Comprehensive Display:** Ensures that all items Link possesses are visible on the HUD, allowing players to easily access and manage their inventory.
    - **User Guidance:** Highlights the selected item, guiding players in making quick and informed decisions during gameplay.
  
  - **Usage Example:**
    ```c
    // When the HUD is rebuilt or inventory changes
    Hud_DrawInventoryItems();
    ```
    - **Explanation:** Refreshes the inventory display, ensuring all items are correctly shown and the selected item is highlighted.

#### **4. `Hud_DrawProgressIcons` Function**

```c
static void Hud_DrawProgressIcons() {
  // Example for drawing pendants or crystals
  for (int i = 0; i < kProgressIconCount; i++) {
    if (Link_HasProgressIcon(i)) {
      uint16 *icon_pos = &hud_tile_indices_buffer[HUDXY(15 + i, 0)];
      Hud_DrawItem(icon_pos, Hud_GetIconForProgress(i));
    }
  }
}
```

- **Simplified Explanation:**
  - The `Hud_DrawProgressIcons` function displays progress-related icons, such as pendants or crystals, on the HUD. It checks which icons Link has obtained and draws them at designated positions.

- **Detailed Explanation:**
  - **Functionality:**
    - **Loop Through Progress Icons:**
      - Iterates from `0` to `kProgressIconCount - 1`.
      - **`if (Link_HasProgressIcon(i))`:** Checks if Link has obtained the progress icon (e.g., a pendant or crystal) at index `i`.
        - **`uint16 *icon_pos = &hud_tile_indices_buffer[HUDXY(15 + i, 0)];`:** Determines the position on the HUD where the progress icon should be drawn.
        - **`Hud_DrawItem(icon_pos, Hud_GetIconForProgress(i));`:** Draws the progress icon's graphic on the HUD.
  
  - **Purpose:**
    - **Progress Tracking:** Allows players to easily monitor their progress by displaying collected pendants, crystals, or other significant items.
    - **Visual Milestones:** Serves as visual milestones, indicating how close Link is to completing his quest or achieving specific goals.
  
  - **Usage Example:**
    ```c
    // When Link obtains a new pendant
    Link_ObtainProgressIcon(PENDANT_FOREST);
    Hud_DrawProgressIcons();
    ```
    - **Explanation:** Registers the acquisition of the Forest Pendant and updates the HUD to display its icon.

### **b. Summary of HUD Drawing Functions**

- **`Hud_DrawItem`:** Renders a specific item on the HUD by copying its graphic tiles to the designated position.
  
- **`Hud_DrawNxN`:** Draws a grid of tiles (width `w` and height `h`) from a source array to a destination in the HUD's tile buffer, useful for larger HUD components.
  
- **`Hud_Copy2x2`:** Copies a small 2x2 tile area from a source to a destination within the HUD's tile buffer, facilitating the duplication or movement of small graphical sections.
  
- **`Hud_DrawFlashingCircle`:** Adds a flashing circle effect around a selected item to highlight it, enhancing visual emphasis and user feedback.
  
- **`Hud_DrawSelectedYButtonItem`:** Highlights the currently selected Y-button item by drawing a flashing circle around it using the selected palette.
  
- **`Hud_DrawBox`:** Creates a bordered rectangular box on the HUD by placing corner, vertical, and horizontal border tiles between specified coordinates and filling the interior with a background tile.
  
- **`Hud_DrawHearts`:** Iterates through each heart slot on the HUD and updates it to display either a full or empty heart based on Link's current health.
  
- **`Hud_DrawMagicMeter`:** Updates the magic meter on the HUD by determining how many magic units should be filled or empty based on Link's current and maximum magic levels.
  
- **`Hud_DrawInventoryItems`:** Iterates through all inventory slots, drawing each item that Link possesses and highlighting the selected item with a flashing circle.
  
- **`Hud_DrawProgressIcons`:** Displays progress-related icons, such as pendants or crystals, on the HUD by checking which icons Link has obtained and drawing them at designated positions.
  
- **Additional Drawing Functions:**
  - Depending on the complexity of the HUD, there may be more specialized drawing functions to handle unique HUD elements or effects.

---







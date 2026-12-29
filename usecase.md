# Plano use cases

This guide presents what you can do in Plano, then applies it to a complete example, a [two-level school](#8-example-build-a-school). To follow along with the same data, open the [school sample](examples/school.city.json) with **Load project** in the header. Save your current project first, because loading replaces it.

## Use case flow chart

```mermaid
flowchart TD
    start([Open Plano]) --> source{Existing project?}
    source -- No --> name[Name the project<br/>Objects > Project]
    source -- Yes --> load[Load project]
    load --> select
    name --> select

    select[["Select an object type<br/>Project, Building, BuildingRoom..."]]

    select --> attributes[Attributes tab<br/>Define what the type describes]
    select --> objects[Objects tab<br/>Add objects and fill in their values]
    select --> dashboard[Dashboard tab<br/>Explore the hierarchy]
    select --> templates[Templates tab<br/>Lay out PDF sheets]

    attributes --> attributeActions[Add, rename, reorder,<br/>or delete attributes]
    objects --> objectActions[Add in batch, duplicate, nest,<br/>lock, edit, or delete objects]
    objects --> typeActions[With Project selected:<br/>add object types, set units]
    dashboard --> dashboardActions[Filter, set aliases, choose<br/>attributes, take a screenshot]
    templates --> templateActions[Import a PDF, place fields,<br/>download the combined PDF]

    attributeActions --> more{Another type?}
    objectActions --> more
    typeActions --> more
    dashboardActions --> more
    templateActions --> more
    more -- Yes --> select
    more -- No --> save[Save project<br/>.plano file]
    save --> export[Optional export<br/>CityJSON or IFC]

    claude([Claude, through MCP]) -. reads and edits .-> select
```

Almost every action applies to one object type, so selecting the type is the step you repeat most.

## 1. Select the object type

The list at the top left of every tab sets the type you are working on. Open it and choose a type. `Project` stands for the project itself.

![Object type list opened on the Objects tab](images/01-select-type-open.png)

The selection is shared by the four tabs: choose `BuildingRoom` once, and it stays selected when you change tabs. The buttons beside the list act on that type.

**Objects:** the green button adds a room, and the cards below are the project's rooms.

![BuildingRoom selected on the Objects tab](images/02-select-type-objects.png)

**Attributes:** the green button adds an attribute to every room.

![BuildingRoom selected on the Attributes tab](images/03-select-type-attributes.png)

**Templates:** the button at the bottom imports the PDF used as the sheet for rooms.

![BuildingRoom selected on the Templates tab](images/04-select-type-templates.png)

**Dashboard:** the map keeps showing every type. The edit button chooses what is displayed on the rooms.

![BuildingRoom selected on the Dashboard tab](images/05-select-type-dashboard.png)

### Add a type to the list

New projects start with `Building`, `BuildingStorey`, and `BuildingRoom`. To add another CityJSON type, such as `BuildingPart` or `BuildingFurniture`:

1. In **Objects**, select `Project`.
2. Click the green **Add object type** button.
3. Choose the type and confirm with the green button beside it.

![Adding the BuildingFurniture type](images/06-add-object-type.png)

To remove a type, select it in **Objects** and click **Remove Type**. The button appears only when the type has no objects.

## 2. Define attributes

An attribute describes every object of a type: a room number, an area, a photo. In **Attributes**, select the type, click **Add attribute**, then enter a name and choose a type. The attribute's type cannot be changed later.

![Adding a Text attribute to BuildingRoom](images/07-add-attribute.png)

| Use | Attribute types |
| --- | --- |
| Text and links | Text, Multiline Text (Markdown), URL |
| Numbers | Integer, Number |
| Measurements | Length, Distance, Area, Volume, Angle, Slope, Speed, Time, Mass Density |
| Costs | Currency, Cost per Area |
| Totals | Children Summation, Attribute Summation |
| Other | Boolean, Date, Image, Object Reference |

- **Reorder** attributes with the handle or the position number. The first one is marked **Primary** and names the objects.
- **Edit** renames an attribute. **Delete** removes it and all its values, after confirmation.
- The built-in `guid` can be moved but not edited or deleted.
- **Multiline Text** can display other attributes and images inside the text. See an [example](#show-an-instance-attribute-on-a-sheet).

### Add up values

Choose what a summation adds in the **Attributes** tab, when you create or edit the attribute. Every object of the type shares the choice, and its card shows the total, updated when a value changes. For an instance attribute, choose on the object's card instead.

- **Children Summation** adds one attribute of the direct children, for example the area of the rooms of a storey. Choose the children type, then enter the GUID of its attribute.
- **Attribute Summation** adds attributes of the same object, for example several Children Summations. The top one defines the unit; the others must have the same type.

Each field shows the attribute's name. Click it to edit the GUID, or clear the GUID to remove the attribute. An invalid GUID is shown in red with its cause and left out of the total. Only numbers, measurements and costs can be added. The total is 0 when the object has no children of the chosen type.

![Children Summation adding the area of the rooms](images/26-children-summation.png)

![Attribute Summation adding the rooms area and the terrace area](images/27-attribute-summation.png)

The card of the storey shows both totals:

![Totals on the card of a storey](images/28-summation-totals.png)

### Choose units

In **Objects**, select `Project`. Under the project card, choose the unit, the number of decimals, and the date format for each attribute type. Changing a unit changes only the display; the stored value stays the same.

![Project card and attribute units](images/08-project-and-units.png)

## 3. Add and edit objects

In **Objects**, select the type and click the green add button. Choose the **Parent Object** that contains the new object. **Batch add** creates up to 1000 objects under the same parent.

![Adding four rooms under room 100](images/09-new-room.png)

The new objects appear as cards, grouped by parent. Fill in their attributes directly on the card; each value saves when you leave the field. The buttons on a card are:

| Button | Action |
| --- | --- |
| Duplicate | Copies the room and its values (rooms only) |
| Lock | Prevents changes to the values until unlocked, for the current session |
| Edit | Changes the parent and manages instance attributes |
| Delete | Deletes the object after confirmation; its children move to its parent |

Click a name or GUID to copy the GUID, for example to fill in an **Object Reference**.

### Describe a single object

An instance attribute belongs to one object instead of the whole type. Click **Edit** on the object's card, then **Add Instance Attribute**. It can also be [printed on a PDF sheet](#show-an-instance-attribute-on-a-sheet) by linking it in a Multiline Text attribute.

![Instance attribute of the principal's office](images/10-instance-attribute.png)

## 4. Explore the hierarchy

The **Dashboard** shows which objects contain which. Use the arrow on an object to hide or show its children. Click an object to find its card in **Objects**.

![School hierarchy with both wings collapsed](images/11-school-hierarchy.png)

Drag the map or use the arrow keys to move it. Zoom with the buttons or Ctrl/Command + scroll. **Reset view** recenters the map, and **Take screenshot** saves the visible part as a PNG image.

### Choose what each type shows

Select a type and click **Edit hierarchy attributes**. Check the attributes to display, and enter an **Alias** to show another label, such as `Room` instead of `BuildingRoom`.

![Alias and displayed attributes of BuildingRoom](images/12-hierarchy-attributes.png)

### Show one branch

Click **Filter hierarchy**, then choose the root object and the orientation. **Reset** in this window returns to the whole project.

![Filter set to the gym wing](images/13-hierarchy-filter.png)

![Hierarchy of the gym wing only](images/14-gym-wing.png)

The filter also limits the **Objects** tab: here, only the gym wing's rooms are listed. Click the **Dashboard visibility** button to list all the objects again.

![Objects limited to the gym wing](images/15-dashboard-visibility.png)

## 5. Produce PDF sheets

A template turns each object of a type into a PDF sheet.

1. In **Templates**, select the type and import a PDF of one to five pages with the button at the bottom.
2. Click **Add attribute field** and choose the attribute, font, size, and style. A field can also show an attribute of the project or of a parent, such as the building's name on a room sheet.
3. Drag the field into place, and drag its bottom-right handle to resize it. Command-click a field to edit or delete it.
4. Click **Download PDF** to get one document containing every type that has a template.

![Room sheet with three attribute fields](images/16-template-editor.png)

![Adding the room name field](images/17-template-field.png)

![Exported sheet of room 102A](images/19-exported-page.png)

### Show an instance attribute on a sheet

Instance attributes are not listed in **Add attribute field**, because they belong to a single object. To print one, link it in a **Multiline Text** attribute, then place that attribute on the template:

1. In **Attributes**, add a Multiline Text attribute to the type, for example `Description` on `BuildingRoom`.
2. In **Objects**, click the instance attribute's name on the object's card to copy its GUID.
3. In that object's `Description`, write the GUID between brackets, such as `[38vXVSEZHB9v3Zmqh3NwJB]`. Add `?` before the closing bracket to hide the line when the value is empty.
4. In **Templates**, add a field for `Description`.

![Instance attribute linked in the description of the principal's office](images/24-link-instance-attribute.png)

The card and the exported sheet show the instance attribute's value in place of its GUID, and follow its later changes.

![Exported sheet showing the instance attribute's value](images/25-exported-instance-attribute.png)

### Pages and settings

The first page is **Main**, and it is required. Long Multiline Text continues on the **Middle** pages, then on the **Overflow** page, which repeats as needed.

**Template settings** controls the order of the types, the blank pages, and which types are included.

![Template settings of BuildingRoom](images/18-template-settings.png)

## 6. Save and export

Plano keeps your changes in the browser, so they are still there after a refresh. Browser data can be erased, so download a copy regularly.

| Need | Action | Can be reopened as a full project |
| --- | --- | --- |
| Keep or share the project | **Save project** in the header (`.plano`) | Yes |
| Use the data in CityJSON software | **CityJSON** in Plano Settings | No |
| Use the data in BIM software | **IFC** in Plano Settings | No |
| Print or send sheets | **Download PDF** in Templates | No |

**Plano Settings**, the gear in the header, also contains the light and dark themes, **Load font** for templates, and **Reset project**, which replaces the project with an empty one after confirmation. On the published site, the icon at the bottom right logs out; the project stays saved in the browser.

![Plano Settings](images/20-plano-settings.png)

## 7. Work with Claude

Plano can be connected to Claude Desktop through MCP. Claude can then read the project, create types, attributes, and objects, fill in values, control the Dashboard, and build templates. For example: "Add ten offices under Level 2 and number them from 220."

Claude's changes apply immediately, without a confirmation in Plano. Save the project first, and lock the objects that must not change. The MCP label in the header is green when connected.

The files needed for this connection are not included in this repository.

## 8. Example: build a school

This example creates a school with an academic wing and a gym wing. It is a functional hierarchy, not a floor plan. The result is the [school sample](examples/school.city.json).

### Set up the project

1. In **Objects**, select `Project` and set **Project Name** to `Riverside School`.
2. Still on `Project`, click **Add object type** and add `BuildingPart`, used here for the wings. It comes with a `name` attribute.
3. In **Attributes**, add a Text attribute called `Name` to `Building`, then to `BuildingStorey`.
4. Select `BuildingRoom` and add two Text attributes, `Number` then `Name`. Move `Name` to position 2, so that `guid` is last. Text allows room numbers such as `101A`.

### Add the building, wings, and levels

1. In **Objects**, select `Building`, add one, and name it `Riverside School` on its card.
2. Select `BuildingPart` and add two objects with the Building as their parent. Name them `Academic Wing` and `Gym Wing`.
3. Select `BuildingStorey`. Add `Level 1` and `Level 2` under Academic Wing, and another `Level 1` under Gym Wing.

![The two wings under the school building](images/21-school-wings.png)

### Add the classrooms

1. Select `BuildingRoom`. Add `100` / `Main Corridor` under Academic Wing's Level 1, and `200` / `Second Floor Corridor` under Level 2.
2. Add a room with corridor `100` as its parent and **Batch add** set to 4. Fill in the cards as classrooms `101` to `104`.
3. Do the same under corridor `200` with 8 rooms, `201` to `208`.
4. Add a `Classroom Closet` under each classroom, numbered after it: `101A` under `101`.

![Four new rooms under the main corridor, ready to fill in](images/22-batch-classrooms.png)

Then add the other academic rooms:

| Parent | Number | Name |
| --- | --- | --- |
| Main Corridor `100` | `110` | Lobby |
| Main Corridor `100` | `111`, `112` | Student Bathroom |
| Main Corridor `100` | `113` | Accessible Bathroom |
| Main Corridor `100` | `120` | Teachers Lounge |
| Teachers Lounge `120` | `120A` | Lounge Bathroom |
| Teachers Lounge `120` | `120B` | Lounge Closet |
| Teachers Lounge `120` | `121` | Principal's Office |
| Second Floor Corridor `200` | `210`, `211` | Student Bathroom |
| Second Floor Corridor `200` | `212` | Accessible Bathroom |

### Link the principal's office to the corridor

The office is inside the Teachers Lounge but also opens onto the main corridor. An object has only one parent, so the second link is an instance attribute:

1. Click the name of corridor `100` to copy its GUID.
2. Click **Edit** on room `121`, then **Add Instance Attribute**. Name it `Connected Corridor GUID` and keep the `Text` type.
3. Close the window and paste the GUID on the card.

The sample uses Text. Choose `Object Reference` instead to have Plano check that the GUID exists and display the corridor's name.

![Principal's office with its connected corridor](images/23-principal-office.png)

### Add the gym wing

Add these rooms, starting with the corridor under Gym Wing's Level 1:

| Parent | Number | Name |
| --- | --- | --- |
| Level 1 (Gym Wing) | `130` | Gym Corridor |
| Gym Corridor `130` | `131` | Gymnasium |
| Gym Corridor `130` | `132` | Changing Room A |
| Gym Corridor `130` | `133` | Changing Room B |
| Gym Corridor `130` | `134` | Accessible Changing Room |
| Gym Corridor `130` | `135` | PE Teachers Office |
| Changing Room A `132` | `132A` | Changing Room Toilets |
| Changing Room B `133` | `133A` | Changing Room Toilets |

### Check and save

1. In **Dashboard**, set the aliases `Wing`, `Floor`, and `Room` for `BuildingPart`, `BuildingStorey`, and `BuildingRoom`, and choose the attributes to display.
2. Filter on each wing to check it, as in [Show one branch](#show-one-branch).
3. Click **Save project**.

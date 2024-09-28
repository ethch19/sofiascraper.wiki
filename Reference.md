# Table of Contents
- [Database Structure](#database-structure)  
   - [Schemas](#schemas-user_schema-fixed_schema)
   - [Items](#items-main-content)
   - [Commits](#commits-history-)
   - [States](#states--doc_fields)
   - [User Metadata](#user-specific-metadata)
   - [Hierarchy](#hierarchy)
   - [Resources](#resources)
- [CSV to Notion](#csv-to-notion) 

***

# Database Structure
uuid are used to reference external objects

- commonly contain dashes(`-`)
- uuid v4 (check docs), 36 chars

id are used internally (within the same file)

- no dash, 40 chars


## Schemas (`user_schema[]`, `fixed_schema[]`)
Linked to `items` json

### `user_schema[]` = array containing array
The uuid of `attribs[]` and in the `options[].attribs[]` are LINKED

- `0` = uuid
- `1` = dict/obj
    - `key`
    - `name`
    - `plural`
    - `shared` = (boolean) true
    - `attribs[]` = array containing array (not always here)
        - `0` = uuid
        - `1` = dict/obj
            - `name`
            - `filter`
            - `plural`
    - `options[]` = array containing array
        - `0` = uuid
        - `1` = dict/obj
            - `key` = in string (contains both numbers and string)
            - `name`
            - `attribs[]` = array containing array
                - `0` = uuid (repeated)
                - `1` = dict/obj
                    - `name` = in string (but is a number)
            - `shared` = (boolean) true

### `fixed_schema[]` = array containing array

- `0` = uuid
- `1` = dict/obj
    - `key`
    - `name`
    - `plural`
    - `shared` = (boolean) true
    - `attribs[]` = array containing array (not always here)
        - `0` = uuid
        - `1` = dict/obj
            - `name`
            - `filter`
            - `plural`
    - `options[]` = array containing array
        - `0` = uuid
        - `1` = dict/obj
            - `key` = in string (contains both numbers and string)
            - `name`
            - `attribs[]` = array containing array
                - `0` = uuid (repeated)
                - `1` = dict/obj
                    - `name` = in string (but is a number)
            - `shared` = (boolean) true

![](https://github.com/ethch19/sofiascraper/blob/65e793da86b07806baf1ad203d081e44fd4e6d69/img/image.png)

The “Phase” with the long paragraph of introduction is container in the `items` json with a unique ID. It contains `children[]` which is essentially the contents of the phase on the right pane. The organisation of these items are done according to `sofia:grouping:group` or something similar (sitting inside `doc`). The children of these items are then displayed when you click into them, showing the exact some logic.

- Question is: how would I know where/which item to start at? What is my root?
    
    Star from `user-metadata` and let user choose what year/curriculum they want to export. Using the uuid from that, find all the relevant items from `items`.
    

## Items (main content)

Dict/Obj

`id` = 40char uuid

- `code` = like a key, same `item` repeated in different places have the same code
- `uuid`
- `owner` = id of admin (1, 8964, 6951, 4826) OR null
- `type` = r, A, E, U, O, Z, M, Y, I
    - Y = year (main page)
    - U = unit
    - E = event
    - O = objective
    - M = module
    - I = ?? (Specialty/Topic)
    - Z = exam
    - A = actual content
        - normally has “O”’s under it
    - r = root
        - key = same uuid as the file (`curriculum`)
        - `metadata["steps"]`  = progress (very brief)
- `created_at`
- `title`
- `subtitle` = normally details of author
- `text` = LOs or the actual body text
- `position` = z-index?
- `metadata` = dict/obj
    - `AOCP[]` = `0` keys referenced to `schemas` (AOCP=Area Of Clinical practice)
    - `COMP[]` = `0` SIM, DIRECT, INDIRECT (COMP=Level of Competence, DIRECT/INDIRECT=Direct/Indirect supervision, SIM=Simulation)
    - `PSP_TYPE[]` = `0` keys referenced to `schemas` (PSP=Practical Skills and Procedures)
    - `DOM[]` = array of keys referenced to `schemas` (DOM=Domains)
    - `OFG[]` = array of keys referenced to `schemas` (OFG=Outcomes For Graduates)
    - **SOME RANDOM UUID** (unique to this field) storing an array of more uuid (referenced to `items`)
    - `atom-atom[]` = array of ids referenced to `items`
    - `event-outcome[]` = array of IDs referenced to `items`
    - `outcome-outcome[]` = array of IDs referenced to `items`
    - `unit-outcome[]` = array of IDs referenced to `items`
    - `outcome-atom[]` = array of IDs referenced to `items`
    - `assessment-outcome[]` = array of IDs referenced to `items`
    - `speciality[]` = array of IDs referenced to `hierarchy.specialities[]`
    - `conditions[]` = array of IDs referenced to `hierarchy.conditions[]`
    - `ICSM_DOMAIN[]` = array of IDs referenced to `schema`
    - `implements[]` = array of IDs referenced to `items` (implements another obj properties?)
    - `EMPHASIS[]` = “A” OR “C”
    - `steps[]` = array of dicts/objs related to curriculum progression
        - `code` = format `Y[n]`
        - `name` = year of step
        - `source` = “chosen” OR “predicted”
- `user_schema[]` = everything referenced to `user_schema[]` in `schemas`
    - `0` = `ser_schema[].uuid`
    - `1` = dict/obj
        - `key`
        - `name`
        - `plural`
        - `attribs[]` = array containing array (not always here)
            - `0` = uuid
            - `1` = dict/obj
                - `name`
                - `filter`
                - `plural`
        - `options[]` = array containing array
            - `0` = uuid
            - `1` = dict/obj
                - `key` = in string (contains both numbers and string)
                - `name`
                - `attribs[]` = array containing array
                    - `0` = uuid (repeated)
                    - `1` = dict/obj
                        - `name` = in string (but is a number)
                - `shared` = (boolean) true
- `children[]` = array of IDs of `items`
- `doc` = dict/obj (something related to events?, doc=documentations)
    - `typeName` = type of object this is?
    - `sofia:grouping:group`
    - `sofia:grouping:band`
    - `meta:level:fheq`
    - `meta:credits:ects`
    - `meta:duration` = “2h30”
    - `approval:risk` = “Yes”
    - `approval:ethics` = “Yes
    - `approval:groupSize` = 12
    - `info:hours:contact` = 2
    - `teaching:plan:steps`
    - `teaching:resources:hardware`
    - `teaching:resources:software`
    - `teaching:resources:stationery`

## Commits History `[]`

`id` =  unique

`curriculum_id` = identical to `id`

`name` = year of commit

`node` = unique, uuid

`created_at`

`updated_at`

`archived_at`

`commit_message` = message

`owner_name` = name of commit owner

`academic_year` = year of curriculum

`weekday1_offset` = default, 0 = monday (positive offset moves consecutively)

`week_dates` = dict/obj containing lists of all the weeks of term time

- `“”` = `[n]`
    - `[n][0]` = date of start of week
    - `[n][1]` = null
    - `[n][2]` = week’s index

## States + `doc_fields`

`id` = related to `bundle_id` in `user-metadata`

`tag_types` = type of tags (below), referenced to `items.metadata[]`

```json
"conditions",
"presentations",
"speciality",
"assessment-outcome",
"atom-atom",
"event-outcome",
"implements",
"outcome-atom",
"outcome-outcome",
"e8cadd4f11ae2dd91352717b4b92a0f73a237e4c",
"06a66a231a7e3ee9b33994770893d7a7c70c3538",
"unit-outcome"
```

`node_types` = types of UI components

`doc_fields` = data related to `doc` + tags with the `:` separator

- `meta:*`
- `approval:*`
- `teaching:*`
- `schedule:*`
- `sofia:*`
- `info:*`

## User-specific metadata

`id` = user id (unique to you)

`username` = shortcode

`first_name` = (preferred) first name

`last_name` = last name

`identifiers[]` = array of CID/shortcode

`year` = current year (format: `Y[*n*]`)

`curriculum` = looks like a uuid (of your current curriculum)

`notes` = path to my personal notes

`achievements[]` = array of achievements

### `usersites[]` = array of sites user can access

- `id`
- `bundle_id` = null
- `user_type` = (string) one of the states (check below)
- `site` = properties of the site
    - `id`
    - `full_name`
    - `domain`
    - `name`

### `steps` = progress in course

- `id`
- `code` = “Y1”-”YX”
- `curriculum` = year of curriculum
- `bundle_id` = id is the same if you progress year to year (your “original” cohort id)
- `created_at`
- `uuid` = in reference to `items` uuid

### `curriculum_group` = current curriculum

- `path` = no idea, some random numbers but in string
- `depth` = (int) curriculum’s progression year (ie y3 course)
- `name`
- `slug` = UCAS code
- `type_label` = “Programme” (what else?)
- `navigable` = (boolean) true (sofia navigation?)

**States (boolean)**

`is_admin` = admin

`is_editor` = editor

`is_gatekeeper` = perms, access

`is_student` = student

`is_superuser` = su, root

## Hierarchy

`*id` is unique to each list*

### `systems[]` = types of systems

- `id`
- `title`
- `created_at`

### `conditions[]` = every condition/procedure

- `id`
- `expired` = null OR string (year of expiration)
- `type` = null OR “Condition” OR “Procedure”
    - Amount of types = `categoryTypes`
- `title`
- `created_at`
- `systems[]` = array of ID of `systems`
- `related_conditions[]` = array of ID of `conditions`

### `categoryTypes[]` = type of `conditions`

- `id`
- `title` = “Condition” OR “Procedure”

### `specialites[]` = all the specialties

- `id`
- `title`
- `created_at`
- `system` = although in reference to `systems` ID, they’re all = 1

### `classifications[]` = generic type for classifying conditions/systems/presentations (NOT DRUGS, see `formulary[]`)

- `id`
- `title`
- `parent` = reference to ID of `classifications`
- `presentation` = reference to ID of `presentations`
- `condition` = reference to ID of `conditions`
- `system` = reference to ID of `systems`
- `to_presentation` = same as `presentation` but is related
- `_order` = z-index (if have other components on the dimension)

### `presentations[]` = presentations

- `id`
- `title`

### `formulary[]` = drugs

- `id`
- `node_type` = “C” (classification) or “D” (drug)
- `node_type_name` = “Classification” OR “Drug”
- `title`
- `parent` = reference to ID of `formulary`
- `system` = reference to ID of `systems`
- `specialties[]` = empty (assuming a reference to ID of `specialities`)
- `_order` =  z-index (if have other components on the dimension)

## Resources
array of dict/obj containing external links to other resources (outside of Sofia), such as Insendi

`id` 

`uuid` = related to `items.uuid` (items get the resources using the uuid)

`curriculum` = year of curriculum

`event_id` = null

`link` = urls

`text` = hypertext

`visibility` = “show”

`preview` = “on request” OR “never” OR “always”

`created_at`

`updated_at`


# CSV to Notion
[Import data into Notion – Notion Help Center](https://www.notion.so/help/import-data-into-notion)
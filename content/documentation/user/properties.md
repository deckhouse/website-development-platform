---
title: Properties
description: Types of catalog and form properties, and settings for required, editable and hidden properties.
---

For each resource, action or workflow, the DDP administrator can add any number of properties of the following types:

* **Array**: List of values.
* **Boolean**: Boolean value.
* **Date**: Date.
* **Entities**: Entity; one of its properties is selected as the value.
* **Enum**: Enumeration of values, each with a key and a displayed value.
* **JSON**: Text in JSON format.
* **List**: List of values to select one of them.
* **Markdown**: Text in Markdown format.
* **Number**: Number.
* **Object**: Arbitrary object in JSON format.
* **Percentage**: Percentage.
* **String**: String.
* **Teams**: Teams.
* **URL**: String in URL format.
* **Users**: Users.
* **YAML**: Text in YAML format.

Action properties can also have the **RelatedEntities** type: it retrieves directly related entities automatically or lets the user select one or more of them at launch. Its configuration and examples are described in the [Related entities](../admin/actions/overview/#related-entities) section.

## Resources

After you add a property to a resource, it is displayed for all entities of that resource, in their cards and in the catalog table. Each property can have a default value. The value of each property can be changed for each entity separately.

Whether the properties are filled in is checked for each entity. The result of the check is shown on the entity page in the header of the **Properties** block, and its tooltip lists the empty properties.

### Synchronizing resource properties

Entities can end up with properties that the resource does not have. To remove such properties, select **Sync properties** in the resource menu.

During the synchronization:

* the identifier of each resource property is retrieved;
* the list of properties is retrieved for each entity of the resource;
* the entity properties whose names match none of the resource property identifiers are removed from the entity specification.

## Actions and workflows

Each action and workflow has a user form that consists of the properties the user fills in at launch.

## Restrictions

The identifier of each property must:

* contain only the characters `a-z`, `A-Z`, digits or underscores;
* not start with a digit.

## Configuration

A regular property is created optional, editable and visible to the user. A **RelatedEntities** property is created hidden and non-editable; the way it is filled in is set in the [related entities settings](../admin/actions/overview/#related-entities). Enable **Required** if the value is needed to save the form or to launch. The settings are configured for each property separately:

* **Editable**: Allows or prohibits editing the property by the user. If editing a regular property is prohibited, its default value is used when an action or a workflow is launched.
* **Required**: Makes the property required or optional. The value of a required property cannot be empty when actions, workflows and processes are launched and when the entity form is saved. A **Boolean** property always has a value. The value of an optional property can stay empty without affecting the action. When an entity is created or changed through the API, data sources or actions, the required resource properties are not checked.
* **Hidden**: A hidden property is not displayed in entity tables and cards or when actions and workflows are launched.
* **Show in simplified form**: The property is displayed in the simplified form of the process launch window. The other properties keep their default values and are passed at launch. Required properties without a value are displayed in the simplified form regardless of this setting. The setting is available only for process properties.

## Property types

### Array

An **Array** property stores a list of items. Add items with **Add array item**. In the entity form and in the launch form, select the kind of each item:

- **Text**: The value is saved as a string without parsing; the text can span several lines.
- **JSON**: The value is parsed as JSON and saved with its type: object, list, number, boolean or `null`.

If a **JSON** item contains invalid JSON, the form shows "Item N: enter valid JSON" and is not saved. For items already written to the property, for example by a data source, the kind is selected by the stored value.

### Date

A **Date** property holds a date in a user-defined format. In the specification, the value is always stored in ISO 8601 format (`YYYY-MM-DDTHH:mm:ss.sssZ`).

#### Property configuration

A **Date** property has the following settings:

* **Format**: Display format of the date. If the format is not set, the default format `YYYY-MM-DDTHH:mm:ss.sssZ` is used. The format syntax is described in the [Day.js documentation](https://day.js.org/docs/en/display/format). The format affects:
  * how the date is displayed in entity tables and cards;
  * the property value when actions or workflows are launched.
* **Current date by default**: Substitutes the current date as the default value when entities are edited and when actions or workflows are launched.
* **Default value**: Predefined default value. It is not applied if **Current date by default** is enabled.

{{< alert level="info" >}}
If the current date is used as the default value, the property must not be hidden in the user form of an action or a workflow. Otherwise, the current date is not substituted.
{{< /alert >}}

When actions or workflows are launched, values cannot be substituted into a **Date** property with [Go templates](https://pkg.go.dev/text/template).

### List

A **List** property lets the user select one value from a predefined list.

### Enum

An **Enum** property lets the user select one item from a predefined list. Unlike **List**, an **Enum** property uses key-value pairs: the key is stored in the specification, and the value is displayed to the user. The displayed text can be changed without changing the keys.

### Percentage

A **Percentage** property stores a percentage as a number. In the launch form of an action, a workflow or a process, the value is entered as a number from 0 to 100; the form does not accept values outside this range. In the entity form, the value is also entered as a number. In entity tables and cards, the percentage is displayed as a progress bar.

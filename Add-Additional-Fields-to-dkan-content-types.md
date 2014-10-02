FYI I MOVED THIS HERE: http://docs.getdkan.com/node/73

## Adding new fields for dkan content types

### Field setup

Let's add a field to the **Dataset** content type as an example.

+ Go to **/admin/structure/types/manage/dataset/fields** in your browser:

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_0.png)

+ Scroll down till you see the **Add new field** input row:

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_1.png)

+ Let's add a **bureau code** field as an example:

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_2.png)

+ Press **Save** and proceed with the field setup:

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_3.png)

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_4.png)

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_5.png)

### Field configuration as a feature

In order to avoid loosing custom configuration for fields, we need to have some representation of that configuration in code for easy deployments. The way to go is to create a new feature that depends on dkan_dataset_content_types.

+ Go to **/admin/structure/features/create** in your browser.
+ Check the **Field Base** option for your new field.
+ Check the **Field Instance** option for your new field.
+ Check **DKAN Dataset Content Types** as a dependency in the **Dependencies** tab

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_6.png)

+ Generate Feature.
+ Place the Feature somewhere in *sites/all/modules** for your site.
+ Enable Feature.

```bash
drush -y en dkan_dataset_content_types_custom
```

+ Revert Feature 

```bash
drush -y fr --force dkan_dataset_content_types_custom
```

## Overriding existing dkan content type's fields

Download and install features_override

```bash
drush dl features_override
drush -y en features_override
```

+ Let's modify an existing dkan dataset field, for example the author field. Go to **/admin/structure/types/manage/dataset/fields/field_author** and modify the size to 80

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_7.png)

+ Go to **/admin/structure/features/create** in your browser.
+ Check the **Features Override** option for the author field we just modify.
+ Check the **Features Override (Individual -- Advanced)** option for the author field we just modify .
+ Check **DKAN Dataset Content Types** as a dependency in the **Dependencies** tab

![](Add-Additional-Fields-to-dkan-content-types/add_fields_step_8.png)

+ Generate Feature
+ Place the Feature somewhere in *sites/all/modules** for your site.
+ Enable Feature.

```bash
drush -y en dkan_dataset_content_types_overrides
```

+ Revert Feature

```bash
drush -y fr --force dkan_dataset_content_types_overrides
```

+ Always revert this feature with overrides after reverting dkan_dataset_content_types
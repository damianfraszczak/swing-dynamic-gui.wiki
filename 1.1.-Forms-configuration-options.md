## Models 
### BaseDynamicConfig
It is a base for config both tables and forms. It contains the following properties:
- `String dateFormatString` - format used for date formatting by default *dd/MM/yyyy*;
- `String timeFormatString` - format used for time formatting by default *HH:mm*;
- `String dateTimeFormatString` - format used for date and time formatting by default *dd/MM/yyyy HH:mm*;
- `Format doubleFormat` - java fromatter used to format double values by default *NumberFormat.getNumberInstance()*
- `Format integerFormat` - java formatter used to format integer values by default *NumberFormat.getIntegerInstance()*
- `Format currencyFormat` - java formatter used to format currency values by default *NumberFormat.getCurrencyInstance()*
- `Color errorColor` - color used to mark errors on forms by default *Color.RED*
### FormConfig
It is config used for form layout it inhertis fields from BaseDynamicConfig and additionaly consist of the following properties

- `boolean showPlaceholders` - if show placeholders on text fields by default *true*
- `LabelPosition labelPosition` - position of the field label on the form. Available options are:
  - LEFT - show on the left side of the field
  - RIGHT - show on the right side of the field
  - TOP - show on the top side of the field
  - HIDDEN - fields label is hidden

by default *LEFT* is set
- `String labelPostfix` - used to add additional character after label for example to add semi-colon by default *:* is set
- `DynamicFormGroupRenderer formGroupsRenderer` - form groups renderer component. Form can contains from many groups and this component is resposible for layout them. The lib provides following options:
  - `WithoutGroupsFormGroupRenderer` - don't display form groups like groups only like plain fields
  - `TabsGroupsFormGroupRenderer` - display groups utilizing tabs component
  - `FieldsetFormGroupRenderer` - display groups as fieldsets
by default *WithoutGroupsFormGroupRenderer* is used. To implement custom component resposible for rendering groups you need only to implement `DynamicFormGroupRenderer` interface and set it in `FormConfig`. Below there is a code resposible for rendering groups as tabs.
``` java
public class TabsGroupsFormGroupRenderer implements DynamicFormGroupRenderer {
    @Override
    public JComponent renderFormGroups(List<FormGroup> groups) {
        JTabbedPane pane = new JTabbedPane();
        groups
                .forEach(formGroup -> {
                    JPanel panel = new JPanel(DynamicFormUtils.getFormMigLayout());
                    formGroup.getGroupFields().forEach(field -> {
                        panel.add(field, DynamicFormUtils.getDynamicFormLayoutSizeParams(field.getFieldMetadata()));
                    });
                    pane.addTab(formGroup.getName(), panel);

                });
        return pane;
    }
}

```
- `DynamicFormComponentValueProxy componentValueProxy` - this service is responsible for copy values from object to components and vice versa. Providing this mechanism as a service is great if you would like to add new components for new types of fields 
- `DynamicFormFieldProvider formFieldProvider` - this service is responsible for build fields used in forms
- `DynamicFormValidator validator` - this service is resposible for validation. You can extend this component if you want to write custom validation logic. Currently this service utilize javax.validation package.
- `DynamicFormLabelProvider labelProvider` - this service is resposible for providing labels and placeholders for fields. It is useful to overidde it when you have to implement i18n. By default it uses value form annotation if it is not set it use field name with title case conversion
- `Map<String, SelectOptionProvider> selectProviders` - this is map of services resposible for providing dynamic data to select like components. You use them when you need to load asynchronously data from db or other type of resource
- `List<FormGroupConfig> formGroups` - user defined form groups. Each group consists of name, size and fields in it.

## Annotations
### DynamicFormField
This annotation is used to provide easy to use config for field both used in form and table. It provides following properties: 
- `FieldInputType fieldInputType` - this is type of component used to choose corect field in form and renderer for tables. This options are available:
  - DEFAULT - field component is choosen based on field type
  - COMBOBOX - *JComboBox* is used as a component
  - SELECT - *JList* is used as a component with single select option
  - MULTI_SELECT - *JList* is used as a component with multi select option
  - CHECKBOX - *JCheckbox* is used as a component 
  - TOGGLE - *JToogleButton* is used as a component 
  - PASSWORD - *JPasswordField* is used as a component 
  - DATE - *JFormattedTextField* is used as a component with format configured in *FormConfig*
  - DATE_TIME - *JFormattedTextField* is used as a component with format configured in *FormConfig*
  - TIME - *JFormattedTextField* is used as a component with format configured in *FormConfig*
  - CURRENCY - *JFormattedTextField* is used as a component with format configured in *FormConfig*
  - DOUBLE - *JFormattedTextField* is used as a component with format configured in *FormConfig*
  - INTEGER - *JFormattedTextField* is used as a component with format configured in *FormConfig*
- `FieldSize fieldSize` - size of the field on the form. Similary to web gui frameworks like Bootsrap etc. we use grid like system so each row contains of 12 columns. You can configure how much space your field should have, by default it is a full row.  Available options are:
  - ONE - field takes whole row size
  - TWO - field takes 1/2 row size
  - THREE - field takes 1/3 row size
  - FOUR - field takes 1/4 row size
  - SIX - field takes 1/6 row size
- `boolean displayInForm` - if field should be displayed in a form
- `int formFieldOrder` - order of field on the form
- `String staticOptionsAsCommaSeparatedString` - comma separated list of options used for selects. Not always you need to use enums or any backend data provider to initialize it. In such cases you can provide them in this way
- `String fieldPlaceholder` - placeholder for the field, displayed on the form when not data is provided to it
- `String fieldLabel` - label of field on the form, by default field name
- `boolean displayInTable` - if field should be displayed in a table
- `String tableHeader` - header title for this field, by default field name
- `int tableFieldOrder` - order of table header for field
### DynamicFormGroup
- `String name` - name of group
- `FieldSize size` - size of the form group
- `String[] fields` - array of field names used in group
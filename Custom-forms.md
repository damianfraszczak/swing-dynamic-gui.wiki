## Example of custom generated forms:
| Default SWING LAF  |  Substance LAF |
|---|---|
| ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/simple-tabbed-form.PNG)  |  ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/crud-table-tabs-groups.PNG) |
| ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/simple-form-fieldset-group-validation.png) |  ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/crud-validation.PNG) |

## Creating custom form
- Create used model and add `@DynamicFormField` annotations to some fields, for example
````java
@DynamicFormConfig(
        labelPosition = LabelPosition.TOP,
        formGroups = {
                @DynamicFormGroup(name = "Personal information", size = FieldSize.TWO, fields = {"name", "surname", "sex", "dateOfBirth", "city"}),
                @DynamicFormGroup(name = "Additional info",size = FieldSize.TWO, fields = {"salary", "favouriteColors"}),
        }
)
public class Person {
    @DynamicFormField(fieldSize = FieldSize.TWO)
    @NotEmpty
    private String name;
    @DynamicFormField(fieldSize = FieldSize.TWO)
    @NotEmpty
    private String surname;
    @DynamicFormField
    @NotNull
    private Sex sex;
    @DynamicFormField(fieldInputType = FieldInputType.DATE,  displayInTable = false)
    @NotNull
    private Date dateOfBirth;
    @DynamicFormField(displayInTable = false)
    @NotNull
    private City city;
    @DynamicFormField(fieldInputType = FieldInputType.CURRENCY)
    @Min(0)
    private double salary;

    @DynamicFormField(displayInTable = false,
            fieldInputType = FieldInputType.MULTI_SELECT,
            staticOptionsAsCommaSeparatedString = "red,blue,yellow")
    @NotNull
    private List<String> favouriteColors;


    @Override
    public String toString() {
        return name + " " + surname;
    }
}
````

- Create form context
If you use data which is not available in the moment of creating the form please load them asynchronousloy and after that load them in event dispatch thread. The lib provides convinient method to do in `SwingUtils.invokeInEDT`, for example
```java
// load data from db etc
final List<City> cities = Arrays.asList(new City[]{
                new City("Warsaw"),
                new City("London"),
                new City("London"),
        });
// create config based on annotations defined in model
FormConfig formConfig = DynamicContextBuilder.getFormConfigBasedOnAnnotation(Person.class);
// extend form config to set providers for fields or configure other options
formConfig.addSelectProvider("city", (object, field) -> cities);
// set groups renderer
formConfig.setFormGroupsRenderer(new TabsGroupsFormGroupRenderer());
```
- Create form context
The form context object is a form manager resposible for logic and loading asynchronously data etc. You can load context synchronosuly or asynchronously. In this stage you should also load object to display in form.
```java
DynamicFormContext formContext = DynamicContextBuilder.getFormContextSync(
                Person.builder()
                        .name("John")
                        .surname("Test")
                        .salary(500)
                        .sex(Sex.MALE)
                        .dateOfBirth(new Date())
                        .city(cities.get(0))
                        .favouriteColors(Arrays.asList("red"))
                        .build()
                , formConfig);
```
- Show obtained form in any component. For this example we have used a custom dialog or you can use provided `DynamicFormDialog` for simplify this process
```java
// show form in UI thread
SwingUtils.runInEDT(() -> new ExampleFormDialog(formContext));
```
- Get results

| Default SWING LAF  |  Substance LAF |
|---|---|
| ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/simple-tabbed-form.PNG)  |  ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/crud-table-tabs-groups.PNG) |
| ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/simple-form-fieldset-group-validation.png) |  ![generated form](https://github.com/damianfraszczak/swing-dynamic-gui/blob/master/images/crud-validation.PNG) |




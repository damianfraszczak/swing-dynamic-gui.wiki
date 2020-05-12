To provide custom validation (when *javax.validation* is not sufficient) you can implement interface `DynamicFormValidator` to write custom validation. It is recommended to extends `DefaultDynamicFormValidator` to write custom validation logic. It provides `ValidationResult validate(Object object)` method, check below example:
```java
class AppDefaultDynamicFormValidator extends  DefaultDynamicFormValidator{
    @Override
    public ValidationResult validate(Object object) {
        ValidationResult vr = super.validate(object);
        if(object instanceof  Person   ){
            Person p = (Person) object;
            if(p.getSurname().length() > 30){
                vr.addMessage("surname", "Surname is too long, it can be max 30 characters length");
            }
        }

        return vr;
    }
}
```
and set it in `FormConfig` 
```java
formConfig.setValidator(new AppDefaultDynamicFormValidator());
```
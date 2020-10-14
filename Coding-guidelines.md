Welcome to the openfisca-canada-dts Coding Guidelines wiki!

### Enum standards
* Enums live with variable using them with unless common throughout the project (eg. boolean)
* Class names camel case
* Enum in all caps
* Value human readable
* Enums used for the OF enum approach all include unknown as an option

#### example
```
class IncomeStatus(Enum):
   ALL_INCOME = "lost all income"
   SOME_INCOME = "lost some income"
   UNCHANGED_INCOME = "lost no income"
   UNKNOWN = "unknown"
```
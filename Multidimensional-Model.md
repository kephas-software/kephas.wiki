
## Aims of a multidimensional model
...
### Model dimensions
#### AppFamily
The **AppFamily** is the dimension identifying application families. The application families are specializations at application level, comprising for each layer specializations of their elements. For example, **Kephas** is the bottom-most layer providing core functionality; a general purpose **CRM** system may be built upon it providing common CRM functionality; further on a customer specific layer may be added to customize the CRM core with customer specific needs. Following this principle, an application may be structured in such a way that it enables a maximum reuse of the code.

> The application family is aggregatable because each family may provide a further specialization of an application element which, after aggregation, provide an integral functional view of that element.

> Caution: the number of application families should be kept small, because they may introduce a complexity which can get out of the control quickly. A number of maximum four (4), including System and Kephas, is the recommended one.

#### App
The **App** dimension is used to model multiple applications. One possible use is the association of each model with a persistence store, like a database. 

> By default, Kephas provides the **Kernel** application which can be used to provide primitives to all the other models.

#### Module

#### Scope

#### Aspect
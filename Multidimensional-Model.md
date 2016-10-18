
## Aims of a multidimensional model
...
### Model dimensions
#### AppFamily
The **AppFamily** is the dimension identifying application families. The application families are specializations at application level, comprising for each layer specializations of their elements. For example, **Kephas** is the bottom-most layer providing core functionality; a general purpose **CRM** system may be built upon it providing common CRM functionality; further on a customer specific layer may be added to customize the CRM core with customer specific needs. Following this principle, an application may be structured in such a way that it enables a maximum reuse of the code.

* Aggregatable: yes.

> The application family is aggregatable because each family may provide a further specialization of an application element which, after aggregation, provide an integral functional view of that element.

> Caution: the number of application families should be kept small, because they may introduce a complexity which can get out of the control quickly. A number of maximum four (4), including System and Kephas, is the recommended one.

#### App
The **App** dimension is used to model multiple applications or microservices. 

* Aggregatable: no.

> By default, Kephas provides the **Kernel** application which can be used to provide primitives to all the other models.

#### Module
The **Module** dimension identifies modules within the application. Modules are functional units of an application which are autonomous but at the same time possibly integrated with one another.

* Aggregatable: no.

> The Module dimension is not aggregatable because it splits the application horizontally into autonomous units, which can interact with one another.

#### Scope

The **Scope** Dimension identifies an application scope. Application scopes may be domain models, client models,  services and so on.

* Aggregatable: no.

> The **Scope** dimension is not aggregatable because the scope provides an orthogonal view over the application.

#### Aspect
The **Aspect** dimension identifies orthogonal aspects within the application. Combining them provides an integral view of the model.

* Aggregatable: yes.

> The **Aspect** dimension is aggregatable because it may provide logical aspects of the same element, which, after aggregation, are combined into one integral element.

> By default, Kephas provide a default dimension element named **Main**, identifying the main concern.
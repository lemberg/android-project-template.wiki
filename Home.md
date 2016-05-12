

1. Model setup
  * DatabaseFacade
  * Create LSClient
  * Create server requests
  * Perform server requests
1. Application
  * RecyclerAdapter
  * SimpleListActivit
1. Database
  * DatabaseHelper
  * Implement StubItemDAO

## Model setup
First of all it is needed to instantiate *Model* and DatabaseFacade. Here is an implementation of *Application* class, where *DatabaseFacade* and *Model* were instantiated.

>  public class TemplateApplication extends Application{  
>  
>      @Override
>      public void onCreate() {
>          super.onCreate();    
>          DatabaseFacade.instance(this);
>          Model.instance(this);
>      }
>  }

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 



# H1
## H2
### H3
#### H4
##### H5
###### H6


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

public class Model

Model  is a singleton holder for LSClient and SimpleItemManager.  The following gives an fragment of Model class

```
public class Model {

    private LSClient client;
    private SimpleItemManager simpleItemManager;

    public LSClient getClient() {
        return client;
    }  

    public SimpleItemManager getSimpleItemManager() {
        return simpleItemManager;
    }

    private Model(Context context) {    
        client = new LSClient(context);
        simpleItemManager = new SimpleItemManager(client);
    }
}
```
DatabaseFacade



# H1
## H2
### H3
#### H4
##### H5
###### H6
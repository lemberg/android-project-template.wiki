1. [API](https://github.com/lemberg/android-project-template/wiki/API)
  * Model
  * LoginManager
  * StubItemManager
  * BaseRequestBuilder
  * StubItemRequestBuilder
1. [Application](https://github.com/lemberg/android-project-template/wiki/Application)
  * PaginatedStubRecyclerAdapter
  * MainActivity
  * StubItemVO
1. [Database](https://github.com/lemberg/android-project-template/wiki/Database)
  * DatabaseHelper
  * DatabaseFacade
  * StubItemDAO

  * Model
  * LoginManager
  * StubItemManager
  * BaseRequestBuilder
  * StubItemRequestBuilder

###Model 
*Model* is a holder for managers (for each request separate manager should be implemented, in our case they are: *LoginManager* and *StubItemManager*), also here is created *RequestQueue* and *LSClient* instance. 

You can use constructors to specify request queue or/and login manager.
```
public class Model {

    private LSClient client;
    private LoginManager loginManager;
    private CookieStore cookieStore;
    private RequestQueue queue;

    //Managers
    private ItemStubManager stubManager;

    public LSClient getClient() {
        return client;
    }

    public RequestQueue getQueue() {
        return queue;
    }

    public LoginManager getLoginManager() {
        return loginManager;
    }

    public CookieStore getCookieStore() {
        return cookieStore;
    }

    public ItemStubManager getStubManager() {
        return stubManager;
    }

    private Model(Context context) {
        loginManager = new LoginManager();
        queue = createNewQueue(context);
        client = new LSClient(context, queue, loginManager);  

        stubManager = new ItemStubManager(client);
    }
}
```


Volley *RequestQueue* implementation uses internal cache only by default, so is implemented another, that allows external cache usage. 

*Model* singleton is instantiated in application class.
```
 public class TemplateApplication extends Application{  

    @Override
    public void onCreate() {
        super.onCreate();     
        Model.instance(this);
    }
}
```

The following graphic shows relations between Model and *LSLibrary*.



![Diagram 1](https://github.com/lemberg/android-project-template/blob/project_wiki/wiki_images/image06.png)

###LoginManager 
*public class LoginManager implements ILoginManager*

Responsibilities:

1. Create Login request. that is responsible for login data fetch with no user interaction, if it is required during runtime.
1. Indicate whether login session can be restored
1. Add necessary authentication data to request headers 
1. Add necessary post/get parameters
1. Synchronously restore login data in case of failure (if it is possible)
1. Logout

###StubItemManager
*public class StubItemManager extends SynchronizedDatabaseManager<List<StubItemVO>, Bundle, String>*

*StubItemManager* is only a sample manager. *StubItemManager* can inherit *SynchrondizedDatabaseManager*  if it is needed to work with *SQLite Database* and perform synchronized transaction, or, if  it is not needed, *StubItemManager* can inherit *BaseItemManager*. 
*LSClient* can be set into it. Сlient is used to generate requests and attach them to request queue.

StubItemManager  allows:
* Pulling Page using page id.
```
   public Object pullPage(String id) { return null; }
```
* Synchronized storing or restoring of response into database using DAO.
(tag is used to identify the request). Its syntax is given below.

```
    @Override
    protected boolean synchronizedStoreResponse(List<StubItemVO> response, String tag) {
        return true;
    }
    @Override
    protected List<StubItemVO> synchronizedRetoreResponse(String tag) {  return  null;  }
```





##BaseRequestBuilder 
*public class BaseRequestBuilder*

*BaseRequestBuilder* is optional to use. It can be used to simplify request creation

BaseRequestBuilder class  is used to:
* set request url
* set request method (GET,  POST,  PATCH, DELETE, PUT, HEAD, OPTIONS, TRACE)
* set request format (JSON, XML, JSON_HAL, TEXT, MULTIPART)
* set response format (JSON, XML, JSON_HAL, TEXT, BYTE, IMAGE)
* set request header(s)
* add request header(s)
* set post parameter(s)
* add post parameter(s)
* add get parameter(s)
* set object to post (object to be serialized to post body)
* set response class specifier (class or Type, that returns as parsed error response field of ResultData object)
* set error response class specifier (class or Type, that returns as parsed error response field of ResultData object)

##StubItemRequestBuilder 
*public class StubItemRequestBuilder extends BaseRequestBuilder*

*StubItemRequestBuilder* is a sample of request creation. All requests can inherit *BaseRequestBuilder*. 

For example, here is an implementation of *BaseRequestBuilder* that uses some of the commands shown above:
```
public class StubItemRequestBuilder extends BaseRequestBuilder
{
    private String pageId;

    public StubItemRequestBuilder(String pageId)
    {
        this.pageId = pageId;
        setRequestMethod(BaseRequest.RequestMethod.GET);
        setResponseFormat(BaseRequest.ResponseFormat.JSON);
        Type listType = new TypeToken<List<StubItemVO>>(){}.getType();
        setResponseClassSpecifier(listType);
        setRequestURL(getPath());
    }

    protected String getPath() {
        return “your url”;    }
}
```

  * PaginatedStubRecyclerAdapter
  * MainActivity
  * StubItemVO

###PaginatedStubRecyclerAdapter 
*public class PaginatedStubRecyclerAdapter extends RecyclerView.Adapter<PaginatedStubRecyclerAdapter.ViewHolder>*

*PaginatedStubRecyclerAdapter*  is a sample Adapter for *RecyclerView*.  It’s main feature is possibility to handle pagination. 

It can: 
* enable data load
* disable data load
* load next page (preloading page offset)

The following methods are used to load next page
```
@Override
public void onBindViewHolder(ViewHolder holder, int position) {
   if (position > mItemList.size() - PRE_LOADING_PAGE_OFFSET) {
       loadNextPage();
   }
   StubItemVO itemVO = mItemList.get(position);
   holder.imageView.setImageWithURL(itemVO.getImageURL());
   holder.textView.setText(itemVO.getDescription());
}

@Override
public int getItemCount() {
   return mItemList.size();
}

private void loadNextPage() {
   if (mCanLoadMore && !mOnLoad) {
       mOnLoad = true;
       String pageId = Integer.toString(mPagesLoaded);
       Model.instance().getStubManager().pullPage(pageId);
   }
}

public void enableDataLoad() {
   Model.instance().getStubManager().addDataFetchCompleteListener(listener);
   loadNextPage();
}

public void disableDataLoad() {
   Model.instance().getStubManager().removeDataFetchCompleteListener(listener);
}
```
Figure below shows next page load shema.
![Diagram 1](https://github.com/lemberg/android-project-template/blob/project_wiki/wiki_images/image03.png)

###MainActivity 
*public final class MainActivity extends BaseActivity*

*SimpleListActivity* consists of *CoordinatorLayout* with wrap *RecyclerView*. This class enables data loading in *onCreate* method and disables data loading in *onDestroy* method. 

Here is an example of the *MainActivity* that contains template of usage of adapter with pagination:
```
private StubItemAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        adapter = new StubItemAdapter(this);
        ListView listView = (ListView)findViewById(R.id.list_view);
        listView.setAdapter(adapter);
        adapter.enableDataLoad();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if(adapter != null)
        {
            adapter.disableDataLoad();
        }
    }
```
###StubItemVO
*public class StubItemVO extends AbstractVO*

This class contains data that will be saved in the database and shown in the user interface.

  * DatabaseHelper
  * DatabaseFacade
  * StubItemDAO

###DatabaseHelper 
*public class DatabaseHelper extends SQLiteOpenHelper*

For managing all the operations related to the database , an helper class has been given and is called *SQLiteOpenHelper*. To use *SQLiteOpenHelper*, create a subclass that overrides the *onCreate()*, *onUpgrade()* and *onOpen()* callback methods. The *onUpgrade()* method will simply delete all existing data and re-create the table.

For example, here's an implementation of *SQLiteOpenHelper* that uses some of the commands shown above:

```
public class DatabaseHelper extends SQLiteOpenHelper {

   private static final String DATABASE_NAME = "main_db";

   private static final int DATABASE_VERSION = 1;

   private final Resources appResources;

   DatabaseHelper(Context context) {
       super(context, DATABASE_NAME, null, DATABASE_VERSION);
       this.appResources = context.getResources();
   }

   private static List<String> getInitDatabaseQueries(final Resources theAppResources) {
       final List<String> queryList = new ArrayList<String>();

       queryList.add(theAppResources.getString(R.string.create_table_stub_items));
       //TODO: add other tables here

       return queryList;
   }

   @Override
   public void onCreate(SQLiteDatabase db) {
       Iterator<String> it = getInitDatabaseQueries(this.appResources).iterator();
       while (it.hasNext()) {
           String subQuery = it.next();
           db.execSQL(subQuery);
       }
   }

   @Override
   public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
       //TODO: handle data migration here
   }

}
```
**Note**
`All queries to create set of tables are placed in string resources`

###DatabaseFacade 
*public static class DatabaseFacade*

DatabaseFacade is a singleton that wraps DatabaseHelper and SQLiteDatabase. 

It is used to: 
* open/close a database
* check if database contains any records
* create rawQuery
* save/update/delete database table
* get all records
* clear table
* StubItemDAO 

###public class StubItemDAO extends AbstractDAO

Data access object (DAO) will be used to manage the data. The DAO is responsible for handling the database connection and for accessing and modifying the data. It will also fetch value objects from database.

DAO allows the following methods:
* get/update/save object from database.
* read/remove Items for page Id from database.

The following figure shows retrieve data from database:


![Diagram 3](https://github.com/lemberg/android-project-template/blob/project_wiki/wiki_images/image01.png)
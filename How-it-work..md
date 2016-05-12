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
```
public class TemplateApplication extends Application{  
 
     @Override
    public void onCreate() {
         super.onCreate();    
        DatabaseFacade.instance(this);
          Model.instance(this);
     }
 }
```

*public class Model*

*Model*  is a singleton holder for *LSClient* and *SimpleItemManager*.  The following gives an fragment of *Model* class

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
##DatabaseFacade

*public class DatabaseFacade*

*DatabaseFacade* is a singleton that wraps *DatabaseHelper* and *SQLiteDatabase*. It is responsible for: open/close a database, create query, save/update/delete database table. You can use it without any changes. The following gives an fragment of implementation of *DatabaseFacade* class:
```
public class DatabaseFacade {

    private static DatabaseFacade instance;

    private DatabaseHelper dbHelper;
    private SQLiteDatabase db;
    private final Context context;
    private int openCounter = 0;

    public synchronized DatabaseFacade open()
            throws SQLException {

        if (openCounter == 0) {
            this.dbHelper = new DatabaseHelper(this.context);
            this.db = this.dbHelper.getWritableDatabase();
        }

        this.openCounter++;
        return this;
    }

    public synchronized void close() {
        if (openCounter == 1) {
            this.db.close();
            this.dbHelper.close();
        }

        openCounter--;
    }

    public Cursor query(String theQuery, String[] selectionArgs) {
        return db.rawQuery(theQuery, selectionArgs);
    }

    public long save(String theTable, ContentValues theValues) {
        return db.insert(theTable, null, theValues);
    }

    public int delete(String theTable, String theWhereClause, String[] whereArgs) {
        return db.delete(theTable, theWhereClause, whereArgs);
    }

    public int clearTable(String theTable) {
        return this.delete(theTable, null, null);
    }
```

##Create server requests

public class BaseRequestBuilder

For example, here is an implementation of *BaseRequestBuilder*.
```
public class StubItemRequestBuilder extends BaseRequestBuilder {

   public ItemRequestBuilder() {
       setRequestMethod(BaseRequest.RequestMethod.GET);
       setResponseFormat(BaseRequest.ResponseFormat.JSON);
       Type listType = new TypeToken<List<StubItemVO>>() {}.getType();
       setResponseClassSpecifier(listType);
       setRequestURL(“set your url here”);
   }
}
```
##Perform server requests

*public class ItemStubManager extends SynchronizedDatabaseManager<List<StubItemVO>, Bundle, String>*

In order to perform server request *SynchrondizedDatabaseManager* should be extended. For each request a separate manager should be created. Then it is needed to create fetch request in *getFetchRequest()* method. For example, here's an implementation of *SynchronizedDatabaseManager* that uses some of the commands shown above:
```
public class ItemStubManager extends SynchronizedDatabaseManager<List<StubItemVO>, Bundle, String> {

   private StubItemDAO dao;

   public SimpleItemManager(LSClient client) {
       super(client);
       dao = new StubItemDAO();
   }

   public Object pullPage() {
       return fetchData(getBundleForId("0"));
   }

   @Override
   protected BaseRequest getFetchRequest(LSClient client, Bundle requestParams) {
       ItemRequestBuilder builder = new ItemRequestBuilder();
       return builder.create();
   }

   @Override
   protected String getEntityRequestTag(Bundle params) {
       return getTagFromBundle(params);
   }

   @Override
   protected List<StubItemVO> readResponseFromRequest(BaseRequest request, ResponseData data, String tag) {
       List<StubItemVO> items = (List<StubItemVO>) data.getData();
       if (request != null && !items.isEmpty()) {
           for (StubItemVO item : items) {
               item.setPageId(getReqeustIdFromTag(tag));
           }
           return items;
       } else {
           return null;
       }
   }

   @Override
   protected boolean synchronizedStoreResponse(List<StubItemVO> response, String tag) {
       List<StubItemVO> items = new ArrayList<>(response);
       String requestId = getReqeustIdFromTag(tag);
       dao.removeItemsForPageId(requestId);
       dao.saveData(items);
       return true;
   }

   @Override
   protected List<StubItemVO> synchronizedRestoreResponse(String tag) {
       String requestId = getReqeustIdFromTag(tag);
       return dao.readItemsForPageId(requestId);
   }

}
```


## StubRecyclerAdapter

*public class StubRecyclerAdapter extends RecyclerView.Adapter<RecyclerAdapter.ViewHolder>*

The main feature of *RecyclerAdapteris* is a possibility to load feed. For example, the following methods are useful to load page. 
```
  private void loadPage() {
   Model.instance().getSimpleItemManager().pullPage();
}

public void enableDataLoad() {
   Model.instance().getSimpleItemManager().addDataFetchCompleteListener(listener);
   loadPage();
}

public void disableDataLoad() {
   Model.instance().getSimpleItemManager().removeDataFetchCompleteListener(listener);
}
```




## SimpleListActivity
*public class SimpleListActivity extends BaseActivity*

*SimpleListActivity* consists of *CoordinatorLayout* with wrap *RecyclerView*. It is using *RecyclerAdapter* to disable/enable data loading.
```
public class SimpleListActivity extends BaseActivity {

private StubItemAdapter adapter;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        adapter = new StubItemAdapter(this);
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
}
```

## DatabaseHelper 

To work with a database you need create a subclass of the *SQLiteOpenHelper* class. In this class you need to override the methods to create and update your database. The following gives an example of a *DatabaseHelper*  class .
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


All queries to create set of tables are placed in string resources. For example, this snippet defines the table name and column names for a single table:
```
<resources>
    <string name="create_table_stub_items">
        create table stub_items(
        _id string primary key,
        imageURL string,
        description string,
        isFavorite integer,
        page_id string
        )
    </string>
</resources>
```

## Implement StubItemDAO
*public class StubItemDAO extends AbstractDAO<StubItemVO, String>*

You need to extend *AbstractDAO* and implement abstract methods. The following gives an fragment of implementation of *StubItemDAOclass*. 
```
public class StubItemDAO extends AbstractDAO<StubItemVO, String> {

    private final static String TABLE_NAME = "stub_items";
    private final static String COLUMN_ID = "_id";
    private final static String COLUMN_IMAGE_URL = "imageURL";
    private final static String COLUMN_DESCRIPTION = "description";

    public List<StubItemVO> readItemsForPageId(String pageId) {
        String condition = COLUMN_PAGE_ID + "=?";
        return getData(condition, new String[]{pageId});
    }

    public int removeItemsForPageId(String pageId) {
        String condition = COLUMN_PAGE_ID + "=?";
        return deleteData(condition, new String[]{pageId}, false);
    }

    @Override
    protected String getSearchCondition() {
        return COLUMN_ID + " = ?";
    }

    @Override
    protected String[] getSearchConditionArguments(String theId) {
        return new String[]{theId};
    }

    @Override
    protected String getTableName() {
        return TABLE_NAME;
    }

    @Override
    protected void putObjectDataForSaving(ContentValues theValues, StubItemVO theObj) {
        theValues.put(COLUMN_ID, theObj.getId());
        putObjectDataForUpdate(theValues, theObj);
    }

    @Override
    protected void putObjectDataForUpdate(ContentValues theValues, StubItemVO theObj) {
        theValues.put(COLUMN_IMAGE_URL, theObj.getImageURL());
        theValues.put(COLUMN_DESCRIPTION, theObj.getDescription());
    }

    @Override
    protected String[] getKeyColumns() {
        return new String[]{COLUMN_ID};
    }

    @Override
    protected StubItemVO getObjectFromCursor(Cursor theCursor) {
        int columnId = theCursor.getColumnIndex(COLUMN_ID);
        int columnURL = theCursor.getColumnIndex(COLUMN_IMAGE_URL);
        int columndDescription = theCursor.getColumnIndex(COLUMN_DESCRIPTION);

        StubItemVO item = new StubItemVO();
        item.setId(theCursor.getString(columnId));
        item.setImageURL(theCursor.getString(columnURL));
        item.setDescription(theCursor.getString(columndDescription));

        return item;
    }
}
```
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

*public class ItemStubManager extends*
SynchronizedDatabaseManager<List<StubItemVO>, Bundle, String>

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
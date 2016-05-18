#API
##Model 
Model is a holder for managers (for each request separate manager should be implemented, in our case they are: LoginManager and StubItemManager), also here is created RequestQueue and LSClient instance. 

You can use constructors to specify request queue or/and login manager.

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



Volley RequestQueue implementation uses internal cache only by default, so is implemented another, that allows external cache usage. 

Model singleton is instantiated in application class.

 public class TemplateApplication extends Application{  

    @Override
    public void onCreate() {
        super.onCreate();     
        Model.instance(this);
    }
}


The following graphic shows relations between Model and LSLibrary.


Diagram 1


(LSClient знаходиться в середині LSLibrary та взаємодія з Web API . Model є обгортокю для менеджерів. Стрілками показані потоки даних. LSClient отримує дані з веб сервера і передає їх в DAO де вони зберігаються в базі даних(БД) . Кожен з менеджерів взаэмодіяє б БД через DAO. Менеджери відправляють запит на сервер напряму, тобто без участі DAO)

LoginManager 
public class LoginManager 
implements ILoginManager

Responsibilities:
Create Login request. that is responsible for login data fetch with no user interaction, if it is required during runtime.
Indicate whether login session can be restored
Add necessary authentication data to request headers 
Add necessary post/get parameters
Synchronously restore login data in case of failure (if it is possible)
Logout
StubItemManager 
public class StubItemManager extends SynchronizedDatabaseManager<List<StubItemVO>, Bundle, String>

StubItemManager is only a sample manager. StubItemManager can inherit SynchrondizedDatabaseManager  if it is needed to work with SQLite Database and perform synchronized transaction, or, if  it is not needed, StubItemManager can inherit   BaseItemManager. 
LSClient can be set into it. Сlient is used to generate requests and attach them to request queue.

StubItemManager  allows:
Pulling Page using page id.

   public Object pullPage(String id) { return null; }

Synchronized storing or restoring of response into database using DAO.
(tag is used to identify the request). Its syntax is given below.


    @Override
    protected boolean synchronizedStoreResponse(List<StubItemVO> response, String tag) {
        return true;
    }
    @Override
    protected List<StubItemVO> synchronizedRetoreResponse(String tag) {  return  null;  }






##BaseRequestBuilder 
public class BaseRequestBuilder
BaseRequestBuilder is optional to use. It can be used to simplify request creation

BaseRequestBuilder class  is used to:
set request url
set request method (GET,  POST,  PATCH, DELETE, PUT, HEAD, OPTIONS, TRACE)
set request format (JSON, XML, JSON_HAL, TEXT, MULTIPART)
set response format (JSON, XML, JSON_HAL, TEXT, BYTE, IMAGE)
set request header(s)
add request header(s)
set post parameter(s)
add post parameter(s)
add get parameter(s)
set object to post (object to be serialized to post body)
set response class specifier (class or Type, that returns as parsed error response field of ResultData object)
set error response class specifier (class or Type, that returns as parsed error response field of ResultData object)

##StubItemRequestBuilder 
public class StubItemRequestBuilder
extends BaseRequestBuilder

StubItemRequestBuilder is a sample of request creation. All requests can inherit BaseRequestBuilder. 

For example, here is an implementation of BaseRequestBuilder that uses some of the commands shown above:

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

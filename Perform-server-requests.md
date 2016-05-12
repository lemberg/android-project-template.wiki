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
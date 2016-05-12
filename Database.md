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
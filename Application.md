1. Application
  * RecyclerAdapter
  * SimpleListActivit

# # Application

# StubRecyclerAdapter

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




# SimpleListActivity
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
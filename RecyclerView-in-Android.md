## References
* [Using lists and grids in Android with RecyclerView - Tutorial](http://www.vogella.com/tutorials/AndroidRecyclerView/article.html)
* [StaggeredGridLayoutManager Tutorial](https://inducesmile.com/android/android-staggeredgridlayoutmanager-example-tutorial/)

## RecyclerView.Adapter Example - A table view with header

```
public class ReportsAdapter extends RecyclerView.Adapter<RecyclerView.ViewHolder> {

    private static final int TYPE_REPORT_HEADER = 1;
    private static final int TYPE_REPORT = 2;

    private Context mContext;
    private List<Report> mReports;

    public interface Callback {
        void updateSelection(boolean isSelected);
        void updateMultiSelection(boolean isMultiSelected);
    }

    public ReportsAdapter(Context ctx, List<Report> reports, Callback callback) {
        mContext = ctx;
        mReports = reports;
    }

    @Override
    public int getItemViewType(int position) {
        return position == 0 ? TYPE_REPORT_HEADER : TYPE_REPORT;
    }

    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        LayoutInflater layoutInflater = LayoutInflater.from(mContext);
        switch (viewType) {
            case TYPE_REPORT_HEADER:
                return new ReportHeaderViewHolder(layoutInflater.inflate(R.layout.header_report, parent, false));
            case TYPE_REPORT:
                return new ReportViewHolder(layoutInflater.inflate(R.layout.row_report, parent, false));
            default:
                return null;
        }
    }

    @Override
    public void onBindViewHolder(RecyclerView.ViewHolder viewHolder, int position) {
        if (viewHolder instanceof ReportViewHolder) {
            ((ReportViewHolder) viewHolder).update(mReports.get(position - 1));
        }
    }

    @Override
    public int getItemCount() {
        return mReports.size() + 1; //+1 for header
    }

    class ReportHeaderViewHolder extends RecyclerView.ViewHolder {

        ReportHeaderViewHolder(View itemView) {
            super(itemView);
            TextView mBtnToggle = (TextView) view.findViewById(R.id.btn_toggle);
            mBtnToggle.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    //toggle show/hide reports
                }
            });
        }
    }

    class ReportViewHolder extends RecyclerView.ViewHolder {
        private TextView mReportNameTxtView;
        private TextView mReportAmountTxtView;

        ReportViewHolder(View itemView) {
            super(itemView);
            mReportNameTxtView = (TextView) itemView.findViewById(R.id.report_name_text);
            mReportAmountTxtView = (TextView) itemView.findViewById(R.id.report_amount_text);
        }

        void update(Report report) {
            mReportNameTxtView.setText(TextUtils.isEmpty(report.getName())
                    ? mContext.getString(R.string.report) : expenseReport.getName());
            mReportAmountTxtView.setText(Utils.getFormattedAmountText(mContext,
                    report.getTotal()));
        }
    }
}
```
As you can see, to create an adapter, you need to override the following methods: 

* ```public int getItemCount()``` it returns the total number of items in the recycler view. 
* ```public int getItemViewType(int position)``` it returns the view type at specific position. This enables the recycler view to have different type of rows with different view types. 
* ```public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType)``` it returns different view holder for different view type. View holder takes a view and holds its subviews for later access. 
* ```public void onBindViewHolder(RecyclerView.ViewHolder viewHolder, int position)``` it gets called to update the view of different view holders with data. 

Other than overriding the above methods, Adapter's constructor tends to take the following parameters, the Context, a list of model values, and a Callback. The Callback is for the adapter to notify the RecyclerView creator about the events happen on the RecyclerView, like a item is clicked or selected. 

View Holder is another important concept in RecyclerView. It tends to have a constructor which takes a view as parameter, and stores access to its subviews. If the subview needs to handle certain onClick event, it will also set up in the constructor. It may also have another method like ```update(Model m)``` which populates the subviews in the view holder with model data. 

## How to use RecyclerAdapter? 

```
mRecyclerView = (RecyclerView) findViewById(R.id.recycler_view);
mRecyclerView.setLayoutManager(new LinearLayoutManager(this));
//Use Staggered Grid Layout
//mRecyclerView.setLayoutManager(new StaggeredGridLayoutManager(spanCount, StaggeredGridLayoutManager.VERTICAL));
mRecyclerView.setAdapter(new ReportsAdapter(this, CacheManager.get().getReports()));
```
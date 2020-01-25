#### Here is a working sample of lazy loading recycler view.
> AdapterClass for recyclerview

        class AdapterRecycler(recyclerView: RecyclerView):
        RecyclerAdapter<CustomModel, CustomViewHolder>(recyclerView) {

        override fun onBindHolder(holder: CustomViewHolder, data: CustomModel, position: Int) {
            holder.bindViews(data)
        }

        override fun onCreateHolder(parent: ViewGroup, viewType: Int): CustomViewHolder {
            return CustomViewHolder(
                LayoutInflater.from(parent.context).inflate(
                    R.layout.layout_sample,
                    parent,
                    false
                )
            )
        }
    }


> Model class  

    class CustomModel(val firstName: String, val lastName: String)  

> CustomViewHolder class  

    class CustomViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        fun bindViews(customModel: CustomModel) {
            itemView.let {
                it.tv1.text = customModel.firstName
                it.tv2.text = customModel.lastName
            }
        }
    }

This is just a simple adapter class. You just have to extend library's `LazyRecyclerAdapter` class. 
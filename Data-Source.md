Every visualization needs a data source to pull the data to visualize.

You can create a data source by creating a class that implements the interface DataSource. The class has to implement the following method:

    List<DataObject> getData(DataRequest dataRequest);

As data sources a very complex due to the data processing (filters, operations) they have to do, the framework already provides a list of data sources that you can extend depending on the type of data source you want to create.

# StreamDataSource

# FileDataSource

# JpaSpecificationDataSource
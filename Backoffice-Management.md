## Configuration management

Key configuration items for the plug-in's index generation process can be administered through the hybris back-office.

Navigate to **System > Fredhopper Search**.

This explorer tree node contains a direct link to 'FredhopperIndexExport' CronJobs that start the indexing process.

The index configuration instance to be used by this process can be assigned to the job via the "General" tab:

[[images/backoffice_cronjob.png]]

The 'Index Configuration' navigation node shown below enables you to configure all necessary parameters for your indexing process, e.g. locales and meta attributes.

[[images/backoffice_config.png]]

The 'Meta Attributes' assigned here can also be found via their own 'Meta Attribute Data' node.

Here are two examples:

[[images/meta_name.png]]

Note that 'name' is a simple attribute mapping: its value will be retrieved by looking up the attribute value for the product, corresponding to the provided attribute qualifier.

The Fredhopper basetype here is 'asset', representing multilingual free text data, meant for free text search and display purposes. This means that 'name' attribute data is gathered for all configured locales.

The 'isVariantAttribute' boolean flag is set to false; this signifies that the attribute value will be taken from the base product for each variant product.



The following example of a MetaAttribute instance is set up to define the 'price' attribute of a product:

[[images/meta_price.png]]

Here, no 'Attribute Qualifier' is given as there is simply no single corresponding attribute value this value corresponds to.

Instead, a 'Value Provider' is given, referencing the bean which will provide the required value dynamically.


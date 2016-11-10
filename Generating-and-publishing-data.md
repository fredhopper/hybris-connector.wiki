# Overview

The diagram below depicts the flow of the IndexExport job and should give you an overview of the elements at play.

One key concept here is the use of 3 separate Collectors to identify and gather attribute, category and product data. 

The Generator construct is responsible for transposing the collected data to the CSV standard used by Fredhopper.

[[images/Index_Export_overview.png]]

Note that you can implement and inject your own hooks into this process via Spring configuration.

Our CleanUpHook referenced above is a prepackaged example of this design.

# Generating data
## Products

[[images/ProductDataCollector.png]]

The default implementation of the ProductDataCollector bean identifies the products to be indexed via the query executed in the encapsulated FhProductDao.

Note that these ProductModels are retrieved in batches.

To change the search criteria used to identify products, simply override the default FhProductDao query by a custom one tailored to your needs.

Relevant attributes and locales are identified via the supplied configuration IndexConfig object, which is managed in the database.

The ProductDataCollector delegates the conversion of the ProductModel batches to FhProductData objects to the FhProductConverter.

The various populators which are called upon during this conversion can be configured with Spring, as per hybris standard practise.

The Generator, depicted in the general overview above, writes these data transfer objects' id, attribute and category values output to the various CSV files which make up Fredhopper's input.

## Attributes

[[images/MetaAttributeCollector.png]]

The ProductEssentialsPopulator is called upon during ProductModel conversion by the FhProductConverter mentioned above to take care of populating the product identifier and category values.

All other attributes must be specified by their own MetaAttribute type instance. These MetaAttribute definitions are saved to the database in relation to an IndexConfig configuration object.

The IndexConfig object is assigned to an indexing job and will be consulted by the indexing process to collect and convert the meta attribute data.

[[images/MetaAttributeModel.png]]

The MetaAttribute definition specifies if it concerns an attribute at base product or variant product level and identifies the relevant Fredhopper base type.

Note that these definitions can contain a reference to a corresponding attribute qualifier of the (variant) product, or to a Spring bean identifier which will act as a value provider, e.g.:

    <bean id="fhProductPriceValueProvider"
            class="com.fredhopper.connector.index.provider.ProductPriceValueProvider">
            <property name="priceService" ref="priceService" />
    </bean>

## Categories

[[images/CategoryDataCollector.png]]

The top level category in the Fredhopper categorisation concept is called the 'universe'. In most cases a Fredhopper setup has a single 'universe'.

Within the 'fredhoppersearch' extension's Spring bean definition, the top level category name can be set via the 'universe' attribute of the CategoryDataCollector bean.

One or more hybris root categories can be identified by assigning their codes to a FhCategorySource bean, which in turn is consulted by the CategoryDataCollector.

During the generation of the index data files, these root categories will be assigned as children to the top level category('universe') and traversed to populate subcategory data.

The following XML snippet illustrates the bean configuration:

    <bean id="defaultfhCategoryCollector" class="com.fredhopper.connector.index.collector.DefaultCategoryDataCollector">
        <property name="indexCode" value="default"/>
        <property name="indexConfigService" ref="indexConfigService"/>
        <property name="categorySource" ref="fhCategoriesSource"/>
        <property name="converter" ref="fhCategoryConverter"/>
        <property name="universe" value="catalog01"/>
    </bean>

    <bean id="fhCategorySource" class="com.fredhopper.connector.index.provider.FHCategorySource">
        <property name="categoriesQualifier" value="supercategories" />
        <property name="modelService" ref="modelService" />
        <property name="categoryService" ref="categoryService" />
        <property name="findCatalogVersionStrategy" ref="fhFindProductCatalogVersionStrategy" />
        <property name="includeClassificationClasses" value="false" />
    </bean> 

    <bean id="fhCategoriesSource" parent="fhCategorySource">
        <property name="rootCategoryCodes">
            <set value-type="java.lang.String">
                <value>categories</value>
            </set>
        </property>
    </bean>

# Publishing your data

The Connector comes with a default REST implementation for the PublishingStrategy interface which is called upon by the PublishingService to upload the data zip and trigger the indexing process.

To configure it to work with your particular Fredhopper instance, please provide proper values for the corresponding properties in the **config/local.properties** files.


## Integration with default hybris logic

Once your data has been successfully generated, published and indexed, the Fredhopper instance is ready to answer queries and serve your site.

As both the search request and response formats for these interactions differ from the hybris standard, the Connector plug-in is provided to port the hybris logic to Fredhopper.

This is achieved by injecting Fredhopper-specific ProductSearchService and SearchResponsePopulator implementations into the existing hybris framework.

You will find the key Spring bean configurations that handle this in the 'fredhoppersearch-query-spring.xml' file.

    <alias name="defaultFhProductSearchService" alias="fhProductSearchService" />
    <bean id="defaultFhProductSearchService" class="com.fredhopper.connector.query.DefaultFhProductSearchService">
        <property name="fhQueryService" ref="fhQueryService" />
        <property name="localeResolutionStrategy" ref="localeResolutionStrategy"/>
        <property name="searchResponseConverter" ref="fhSearchResponseConverter" />
        <property name="siteConfigService" ref="siteConfigService"/>
        <property name="sanitizeIdStrategy" ref="sanitizeIdStrategy"/>
    </bean>
  
    <bean id="fhQueryService" class="com.fredhopper.core.connector.query.service.DefaultFhQueryService">
        <property name="serviceUrl" value="${fh.instance.query.url}" />
        <property name="serviceUsername" value="${fh.instance.username}" />
        <property name="servicePassword" value="${fh.instance.password}" />
        <property name="maxRetries" value="3"/>
    </bean>

## Search

The Fredhopper Query API connects Fredhopper with front-end applications and allows you to create Fredhopper functionalities in your presentation layer.

 The Connector's DefaultFhProductSearchService logic is designed to substitute the standard hybris ProductSearchService implementation.

The provided Fredhopper implementation interacts with the 'Query Language' jar, a software library to manipulate the Fredhopper Query Language, to generate queries and construct response objects.

To execute a search, a 'Query' object is constructed from the various search parameters and passed to the FhQueryService, where a web service call is executed against the Fredhopper instance.

The resulting XML response is passed back to the FhProductSearchService in the form of a 'Page' object.

## Query Result

The Connector relies upon the FhSearchResponseConverter and the implementation of its various populators to translate the result response 'Page' object into a standard hybris ProductCategorySearchPageData DTO.

In doing so, other parts of the hybris front-end can be left virtually untouched, as the various layers above the ProductSearchService need not be changed to work with this form of input.

The FhSearchResponseConverter bean is called from the DefaultFhProductSearchService to populate the DTO. 

The FhSearchResponseConverter itself encapsulates a number of SearchResponsePopulators;

    <alias name="defaultFhSearchResponseConverter" alias="fhSearchResponseConverter" />
    <bean id="defaultFhSearchResponseConverter" parent="abstractPopulatingConverter">
        <property name="targetClass" value="de.hybris.platform.commerceservices.search.facetdata.ProductCategorySearchPageData" />
        <property name="populators">
            <list>   
                <ref bean="fhSearchResponseResultsPopulator" />
                <ref bean="fhSearchResponseQueryPopulator" />
                <ref bean="fhSearchResponsePaginationPopulator" />
                <ref bean="fhSearchResponseFacetsPopulator" />
                <ref bean="fhSearchResponseBreadcrumbsPopulator" />
                <ref bean="fhSearchResponseSortsPopulator" />
                <ref bean="fhSearchResponseFreeTextSearchPopulator" />
                <ref bean="fhSearchResponseCategoryCodePopulator" />
                <ref bean="fhSearchResponseSpellingSuggestionPopulator" />
                <ref bean="fhSearchResponseKeywordRedirectPopulator" />
            </list>
        </property>
    </bean>

    <alias name="defaultFhSearchResponseResultsPopulator" alias="fhSearchResponseResultsPopulator" />
    <bean id="defaultFhSearchResponseResultsPopulator" class="com.fredhopper.connector.query.populator.SearchResponseResultsPopulator">
        <property name="searchResultConverter" ref="fhDocumentSearchResultConverter" />
    </bean>

    <alias name="defaultFhDocumentSearchResultConverter" alias="fhDocumentSearchResultConverter" />
    <bean id="defaultFhDocumentSearchResultConverter" parent="abstractPopulatingConverter">
        <property name="targetClass" value="de.hybris.platform.commerceservices.search.resultdata.SearchResultValueData" />
        <property name="populators">
            <list>
                <ref bean="fhDocumentSearchResultValuePopulator" />
            </list>
        </property>
    </bean>

    <alias name="defaultFhDocumentSearchResultValuePopulator" alias="fhDocumentSearchResultValuePopulator" />
    <bean id="defaultFhDocumentSearchResultValuePopulator"
        class="com.fredhopper.connector.query.populator.DocumentSearchResultValuePopulator">
        <property name="commonI18NService" ref="commonI18NService" />
        <property name="imageFormatMapping" ref="fhImageFormatMapping" />
    </bean>

The 'DocumentSearchResultValuePopulator' is of particular note as it is responsible for extracting the product details from the response.
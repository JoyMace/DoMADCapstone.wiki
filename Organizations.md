Information on how we envision handling of organizations to proceed in the future and current implementation details.

## Undesirable structure of Database

First and foremost, the relationship between Organizations and Countries is `many-to-many`, which lead us to 2 options:
1) We keep a list of organizationIDs for each country that has organizations linked to it (which isn't good database practice), or
2) We learn the optimal practice for a `many-to-many` relationship and implement that.

Due to a lack of time, we decided to use the former strategy. <strong>We do not advice doing it like this</strong>, so we would like to encourage the next group to find a good way to implement a `many-to-many` relationship in this NoSQL Database. A quick Google search will yield you great strategies to implement.

## How to delete the current many-to-many relationship

If you decide to delete the current many-to-many relationship in sight of a better implementation,
1) Delete the `organizationIDs` attribute from the country model, found in `code/models/country.js`
2) Delete the `organizationIDs` line from the `get-country-info API` 
3) Re-run code in the `code/data` folder to re-populate the countries collection (to remove the organizationIDs attributes).

Please note that removing this layout will cause the organization APIs to stop functioning, as they hinge on there being an `organizationIDs` attribute.

## How current organizations were added to the Database

- Loading in organizations was done by writing out dictionaries containing `orgName` and `link` as a JSON array and then using the `mongoimport` command to import organizations to the database. Make sure not to override what is already there.

## How we linked organizations to country models

- Using the `insert-organizations` API, we ran multiple calls to insert organization IDs (with Postman) to specified countries, please find the API specifications at the bottom of the Backend Resources wiki.
- If an error is made and an organization is inserted to an undesired country, you may use the `remove-organizations` API to undo the error (again check Backend Resources wiki for specifications).

## Using Postman to run multiple API calls

Since the `insert-organizations` API can only handle one country at a time, we relied on Postman to make multiple calls using a list of countries to iterate over and pass in as `countryName`.
- We recommend [this tutorial](https://www.youtube.com/watch?v=sZKoBQ1HpKw) for doing this.


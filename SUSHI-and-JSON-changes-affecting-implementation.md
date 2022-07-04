## 6. JSON reports
COUNTER’s JSON working group has come to the conclusion that our JSON format should be changed to be more compact, resulting in smaller files that would be easier to produce, validate, and consume, as well as easier to read and more "JSON like". Key changes are upgrading to the OpenAPI3.1/JSON schema; avoiding duplicate item and parent metadata; simplifying the Performance structure; moving multi-value attributes such as YOP (year of publication) into Performance; and simplifying Type/Value and Name/Value lists. 

The proposed new format could be converted back to the Release 5.0 structure, but some other changes in this consultation will mean the reports may not be directly comparable, including resolving the discrepancy between the JSON and tabular Item Reports. Some elements in the JSON Item Reports are more complex than the corresponding elements in the tabular reports, such as Item_Contributors and Item_Attributes. By replacing the JSON elements with the tabular report elements, we aim to resolve any issues encountered by users requesting these elements, as well as introducing more consistency between report formats.

See the details and comment on these changes at [Discussion 6](https://github.com/Project-Counter/Consultation_5.1/discussions/6)

## 7. SUSHI
We propose a package of changes aimed at making SUSHI more robust, including dropping IP-based authentication for SUSHI services and using APIKey if a replacement is desired; making the “/status” endpoint public (i.e. unprotected) to allow users to easily check whether a specific SUSHI service is live; introducing a new /reports endpoint to return information about the first and last months for which data are available; and introducing separate parameters to our SUSHI API for common extensions to make it possible for report consumers to request filtered views of a Report.

Starting with Release 5.1, the release version number will need to be included in the SUSHI URL path, like so: https://usage.reporting.service/counter5/sushi/r51.

See the details and comment on these changes at [Discussion 7](https://github.com/Project-Counter/Consultation_5.1/discussions/7)

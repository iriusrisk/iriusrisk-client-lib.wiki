# Welcome to the wiki of IriusRisk REST API Java client
This wiki contains the documentation to be able to integrate with IriusRisk REST API from your java code.

All URIs are relative to *https://demo.iriusrisk.com/api/v1*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*BusinessUnitsApi* | [**businessunitsBusinessUnitIdentifierDelete**](BusinessUnitsApi.md#businessunitsBusinessUnitIdentifierDelete) | **DELETE** /businessunits/{businessUnitIdentifier} | Deletes a users business unit
*BusinessUnitsApi* | [**businessunitsBusinessUnitIdentifierGet**](BusinessUnitsApi.md#businessunitsBusinessUnitIdentifierGet) | **GET** /businessunits/{businessUnitIdentifier} | Gets the business unit details.
*BusinessUnitsApi* | [**businessunitsBusinessUnitIdentifierPut**](BusinessUnitsApi.md#businessunitsBusinessUnitIdentifierPut) | **PUT** /businessunits/{businessUnitIdentifier} | Update a users business unit
*BusinessUnitsApi* | [**businessunitsBusinessUnitNameUsersDelete**](BusinessUnitsApi.md#businessunitsBusinessUnitNameUsersDelete) | **DELETE** /businessunits/{businessUnitName}/users | Unassign a list of users from a business unit
*BusinessUnitsApi* | [**businessunitsBusinessUnitNameUsersGet**](BusinessUnitsApi.md#businessunitsBusinessUnitNameUsersGet) | **GET** /businessunits/{businessUnitName}/users | List users from a business unit
*BusinessUnitsApi* | [**businessunitsBusinessUnitNameUsersPut**](BusinessUnitsApi.md#businessunitsBusinessUnitNameUsersPut) | **PUT** /businessunits/{businessUnitName}/users | Assigns users to a business unit
*BusinessUnitsApi* | [**businessunitsBusinessUnitNameUsersUserDelete**](BusinessUnitsApi.md#businessunitsBusinessUnitNameUsersUserDelete) | **DELETE** /businessunits/{businessUnitName}/users/{user} | Removes a user from a business unit
*BusinessUnitsApi* | [**businessunitsGet**](BusinessUnitsApi.md#businessunitsGet) | **GET** /businessunits | Gets a list of all business units
*BusinessUnitsApi* | [**businessunitsPost**](BusinessUnitsApi.md#businessunitsPost) | **POST** /businessunits | Creates a new user business unit
*BusinessUnitsApi* | [**groupsGet**](BusinessUnitsApi.md#groupsGet) | **GET** /groups | Gets a list of all Groups
*BusinessUnitsApi* | [**groupsGroupIdentifierDelete**](BusinessUnitsApi.md#groupsGroupIdentifierDelete) | **DELETE** /groups/{groupIdentifier} | Deletes a users group
*BusinessUnitsApi* | [**groupsGroupIdentifierGet**](BusinessUnitsApi.md#groupsGroupIdentifierGet) | **GET** /groups/{groupIdentifier} | Gets the group details.
*BusinessUnitsApi* | [**groupsGroupIdentifierPut**](BusinessUnitsApi.md#groupsGroupIdentifierPut) | **PUT** /groups/{groupIdentifier} | Update a users group
*BusinessUnitsApi* | [**groupsGroupUsersDelete**](BusinessUnitsApi.md#groupsGroupUsersDelete) | **DELETE** /groups/{group}/users | Unassign a list of users from a group
*BusinessUnitsApi* | [**groupsGroupUsersGet**](BusinessUnitsApi.md#groupsGroupUsersGet) | **GET** /groups/{group}/users | List users from a group
*BusinessUnitsApi* | [**groupsGroupUsersPut**](BusinessUnitsApi.md#groupsGroupUsersPut) | **PUT** /groups/{group}/users | Assigns users to a group
*BusinessUnitsApi* | [**groupsGroupUsersUserDelete**](BusinessUnitsApi.md#groupsGroupUsersUserDelete) | **DELETE** /groups/{group}/users/{user} | Removes a user from a group
*BusinessUnitsApi* | [**groupsPost**](BusinessUnitsApi.md#groupsPost) | **POST** /groups | Creates a new user group
*ComponentsApi* | [**productsRefComponentsComponentRefTestsCwePut**](ComponentsApi.md#productsRefComponentsComponentRefTestsCwePut) | **PUT** /products/{ref}/components/{componentRef}/tests/{cwe} | Updates a single test to a component.
*ComponentsApi* | [**productsRefComponentsComponentRefTestsTestTypeUploadPost**](ComponentsApi.md#productsRefComponentsComponentRefTestsTestTypeUploadPost) | **POST** /products/{ref}/components/{componentRef}/tests/{testType}/upload | Imports test results from different sources to a component
*ControlsApi* | [**productsRefComponentsComponentRefControlsControlRefStatusPut**](ControlsApi.md#productsRefComponentsComponentRefControlsControlRefStatusPut) | **PUT** /products/{ref}/components/{componentRef}/controls/{controlRef}/status | Sets the desired status to a countermeasure
*ControlsApi* | [**productsRefControlsGet**](ControlsApi.md#productsRefControlsGet) | **GET** /products/{ref}/controls | Gets a list of all product countermeasures
*ControlsApi* | [**productsRefControlsImplementedGet**](ControlsApi.md#productsRefControlsImplementedGet) | **GET** /products/{ref}/controls/implemented | Gets a list of all implemented countermeasures of a product.
*ControlsApi* | [**productsRefControlsRequiredGet**](ControlsApi.md#productsRefControlsRequiredGet) | **GET** /products/{ref}/controls/required | Gets a list of all required countermeasures of a product
*CountermeasuresApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost**](CountermeasuresApi.md#librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/countermeasures | Creates new countermeasure in a risk pattern
*CountermeasuresApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut**](CountermeasuresApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/countermeasures | Associates a countermeasure to a threat in a risk pattern.
*CountermeasuresApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](CountermeasuresApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*GroupsApi* | [**businessunitsBusinessUnitIdentifierDelete**](GroupsApi.md#businessunitsBusinessUnitIdentifierDelete) | **DELETE** /businessunits/{businessUnitIdentifier} | Deletes a users business unit
*GroupsApi* | [**businessunitsBusinessUnitIdentifierGet**](GroupsApi.md#businessunitsBusinessUnitIdentifierGet) | **GET** /businessunits/{businessUnitIdentifier} | Gets the business unit details.
*GroupsApi* | [**businessunitsBusinessUnitIdentifierPut**](GroupsApi.md#businessunitsBusinessUnitIdentifierPut) | **PUT** /businessunits/{businessUnitIdentifier} | Update a users business unit
*GroupsApi* | [**businessunitsBusinessUnitNameUsersDelete**](GroupsApi.md#businessunitsBusinessUnitNameUsersDelete) | **DELETE** /businessunits/{businessUnitName}/users | Unassign a list of users from a business unit
*GroupsApi* | [**businessunitsBusinessUnitNameUsersGet**](GroupsApi.md#businessunitsBusinessUnitNameUsersGet) | **GET** /businessunits/{businessUnitName}/users | List users from a business unit
*GroupsApi* | [**businessunitsBusinessUnitNameUsersPut**](GroupsApi.md#businessunitsBusinessUnitNameUsersPut) | **PUT** /businessunits/{businessUnitName}/users | Assigns users to a business unit
*GroupsApi* | [**businessunitsBusinessUnitNameUsersUserDelete**](GroupsApi.md#businessunitsBusinessUnitNameUsersUserDelete) | **DELETE** /businessunits/{businessUnitName}/users/{user} | Removes a user from a business unit
*GroupsApi* | [**businessunitsGet**](GroupsApi.md#businessunitsGet) | **GET** /businessunits | Gets a list of all business units
*GroupsApi* | [**businessunitsPost**](GroupsApi.md#businessunitsPost) | **POST** /businessunits | Creates a new user business unit
*GroupsApi* | [**groupsGet**](GroupsApi.md#groupsGet) | **GET** /groups | Gets a list of all Groups
*GroupsApi* | [**groupsGroupIdentifierDelete**](GroupsApi.md#groupsGroupIdentifierDelete) | **DELETE** /groups/{groupIdentifier} | Deletes a users group
*GroupsApi* | [**groupsGroupIdentifierGet**](GroupsApi.md#groupsGroupIdentifierGet) | **GET** /groups/{groupIdentifier} | Gets the group details.
*GroupsApi* | [**groupsGroupIdentifierPut**](GroupsApi.md#groupsGroupIdentifierPut) | **PUT** /groups/{groupIdentifier} | Update a users group
*GroupsApi* | [**groupsGroupUsersDelete**](GroupsApi.md#groupsGroupUsersDelete) | **DELETE** /groups/{group}/users | Unassign a list of users from a group
*GroupsApi* | [**groupsGroupUsersGet**](GroupsApi.md#groupsGroupUsersGet) | **GET** /groups/{group}/users | List users from a group
*GroupsApi* | [**groupsGroupUsersPut**](GroupsApi.md#groupsGroupUsersPut) | **PUT** /groups/{group}/users | Assigns users to a group
*GroupsApi* | [**groupsGroupUsersUserDelete**](GroupsApi.md#groupsGroupUsersUserDelete) | **DELETE** /groups/{group}/users/{user} | Removes a user from a group
*GroupsApi* | [**groupsPost**](GroupsApi.md#groupsPost) | **POST** /groups | Creates a new user group
*GroupsApi* | [**productsRefGroupsDelete**](GroupsApi.md#productsRefGroupsDelete) | **DELETE** /products/{ref}/groups | Unassigns a list of user groups from a product.
*GroupsApi* | [**productsRefGroupsGet**](GroupsApi.md#productsRefGroupsGet) | **GET** /products/{ref}/groups | List all groups assigned to a product
*GroupsApi* | [**productsRefGroupsPut**](GroupsApi.md#productsRefGroupsPut) | **PUT** /products/{ref}/groups | Assigns groups of users to a product.
*LibrariesApi* | [**librariesLibraryRefDelete**](LibrariesApi.md#librariesLibraryRefDelete) | **DELETE** /libraries/{libraryRef} | Deletes a Library
*LibrariesApi* | [**librariesLibraryRefGet**](LibrariesApi.md#librariesLibraryRefGet) | **GET** /libraries/{libraryRef} | Gets library details
*LibrariesApi* | [**librariesLibraryRefRiskpatternsPost**](LibrariesApi.md#librariesLibraryRefRiskpatternsPost) | **POST** /libraries/{libraryRef}/riskpatterns | Creates new Risk Pattern
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/countermeasures | Creates new countermeasure in a risk pattern
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefDelete**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefDelete) | **DELETE** /libraries/{libraryRef}/riskpatterns/{riskPatternRef} | Deletes a Risk Pattern
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefGet**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefGet) | **GET** /libraries/{libraryRef}/riskpatterns/{riskPatternRef} | Gets Risk Pattern details
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesPost**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases | Creates new use case in a library.
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsPost**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats | Creates a new threat in a library.
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/countermeasures | Associates a countermeasure to a threat in a risk pattern.
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses | Associates weakness to a threat in a risk pattern.
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*LibrariesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost**](LibrariesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/weaknesses | Creates a new weakness in a risk pattern
*LibrariesApi* | [**librariesPost**](LibrariesApi.md#librariesPost) | **POST** /libraries | Creates a Library
*LibrariesApi* | [**productsUploadPost**](LibrariesApi.md#productsUploadPost) | **POST** /products/upload | Creates a new product, library or template from a XML file upload.
*ProductsApi* | [**productsGet**](ProductsApi.md#productsGet) | **GET** /products | Gets a list of all products.
*ProductsApi* | [**productsPost**](ProductsApi.md#productsPost) | **POST** /products | Creates a new product
*ProductsApi* | [**productsRefComponentsComponentRefControlsControlRefStatusPut**](ProductsApi.md#productsRefComponentsComponentRefControlsControlRefStatusPut) | **PUT** /products/{ref}/components/{componentRef}/controls/{controlRef}/status | Sets the desired status to a countermeasure
*ProductsApi* | [**productsRefComponentsComponentRefTestsCwePut**](ProductsApi.md#productsRefComponentsComponentRefTestsCwePut) | **PUT** /products/{ref}/components/{componentRef}/tests/{cwe} | Updates a single test to a component.
*ProductsApi* | [**productsRefComponentsComponentRefTestsTestTypeUploadPost**](ProductsApi.md#productsRefComponentsComponentRefTestsTestTypeUploadPost) | **POST** /products/{ref}/components/{componentRef}/tests/{testType}/upload | Imports test results from different sources to a component
*ProductsApi* | [**productsRefControlsGet**](ProductsApi.md#productsRefControlsGet) | **GET** /products/{ref}/controls | Gets a list of all product countermeasures
*ProductsApi* | [**productsRefControlsImplementedGet**](ProductsApi.md#productsRefControlsImplementedGet) | **GET** /products/{ref}/controls/implemented | Gets a list of all implemented countermeasures of a product.
*ProductsApi* | [**productsRefControlsRequiredGet**](ProductsApi.md#productsRefControlsRequiredGet) | **GET** /products/{ref}/controls/required | Gets a list of all required countermeasures of a product
*ProductsApi* | [**productsRefDelete**](ProductsApi.md#productsRefDelete) | **DELETE** /products/{ref} | Deletes a product
*ProductsApi* | [**productsRefDiagramImageGet**](ProductsApi.md#productsRefDiagramImageGet) | **GET** /products/{ref}/diagram/image | Gets diagram image for product.
*ProductsApi* | [**productsRefGet**](ProductsApi.md#productsRefGet) | **GET** /products/{ref} | Gets product details
*ProductsApi* | [**productsRefGroupsDelete**](ProductsApi.md#productsRefGroupsDelete) | **DELETE** /products/{ref}/groups | Unassigns a list of user groups from a product.
*ProductsApi* | [**productsRefGroupsGet**](ProductsApi.md#productsRefGroupsGet) | **GET** /products/{ref}/groups | List all groups assigned to a product
*ProductsApi* | [**productsRefGroupsPut**](ProductsApi.md#productsRefGroupsPut) | **PUT** /products/{ref}/groups | Assigns groups of users to a product.
*ProductsApi* | [**productsRefPut**](ProductsApi.md#productsRefPut) | **PUT** /products/{ref} | Updates a product
*ProductsApi* | [**productsRefRisksGet**](ProductsApi.md#productsRefRisksGet) | **GET** /products/{ref}/risks | Gets the risks summary of a product
*ProductsApi* | [**productsRefTestsTestTypeUploadPost**](ProductsApi.md#productsRefTestsTestTypeUploadPost) | **POST** /products/{ref}/tests/{testType}/upload | Imports test results from different sources to a product.
*ProductsApi* | [**productsRefThreatsGet**](ProductsApi.md#productsRefThreatsGet) | **GET** /products/{ref}/threats | Gets a list of all threats of a product
*ProductsApi* | [**productsRefUsersDelete**](ProductsApi.md#productsRefUsersDelete) | **DELETE** /products/{ref}/users | Unassigns a list of users from a product.
*ProductsApi* | [**productsRefUsersGet**](ProductsApi.md#productsRefUsersGet) | **GET** /products/{ref}/users | List all users assigned to a product
*ProductsApi* | [**productsRefUsersPut**](ProductsApi.md#productsRefUsersPut) | **PUT** /products/{ref}/users | Assigns users to a product.
*ProductsApi* | [**productsRefUsersUserDelete**](ProductsApi.md#productsRefUsersUserDelete) | **DELETE** /products/{ref}/users/{user} | Unassigns a user from a product
*ProductsApi* | [**productsRefWeaknessesGet**](ProductsApi.md#productsRefWeaknessesGet) | **GET** /products/{ref}/weaknesses | Gets a list of all weaknesses of a product
*ProductsApi* | [**productsRefWeaknessesTestStateGet**](ProductsApi.md#productsRefWeaknessesTestStateGet) | **GET** /products/{ref}/weaknesses/{test_state} | Gets a list of all weaknesses of a product filtered by test state
*ProductsApi* | [**productsUploadPost**](ProductsApi.md#productsUploadPost) | **POST** /products/upload | Creates a new product, library or template from a XML file upload.
*ProductsApi* | [**productsUploadRefPost**](ProductsApi.md#productsUploadRefPost) | **POST** /products/upload/{ref} | Updates an existing product from a XML file upload.
*ProductsApi* | [**rulesProductRefPut**](ProductsApi.md#rulesProductRefPut) | **PUT** /rules/product/{ref} | Executes rules by a product
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsPost**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsPost) | **POST** /libraries/{libraryRef}/riskpatterns | Creates new Risk Pattern
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefCountermeasuresPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/countermeasures | Creates new countermeasure in a risk pattern
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefDelete**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefDelete) | **DELETE** /libraries/{libraryRef}/riskpatterns/{riskPatternRef} | Deletes a Risk Pattern
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefGet**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefGet) | **GET** /libraries/{libraryRef}/riskpatterns/{riskPatternRef} | Gets Risk Pattern details
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses | Associates weakness to a threat in a risk pattern.
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*RiskPatternsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost**](RiskPatternsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/weaknesses | Creates a new weakness in a risk pattern
*RisksApi* | [**productsRefRisksGet**](RisksApi.md#productsRefRisksGet) | **GET** /products/{ref}/risks | Gets the risks summary of a product
*RolesApi* | [**rolesPost**](RolesApi.md#rolesPost) | **POST** /roles | Creates a new Role
*RolesApi* | [**rolesRoleNameDelete**](RolesApi.md#rolesRoleNameDelete) | **DELETE** /roles/{role_name} | Deletes an existing role
*RulesApi* | [**rulesProductRefPut**](RulesApi.md#rulesProductRefPut) | **PUT** /rules/product/{ref} | Executes rules by a product
*TemplatesApi* | [**productsUploadPost**](TemplatesApi.md#productsUploadPost) | **POST** /products/upload | Creates a new product, library or template from a XML file upload.
*TestsApi* | [**productsRefComponentsComponentRefTestsCwePut**](TestsApi.md#productsRefComponentsComponentRefTestsCwePut) | **PUT** /products/{ref}/components/{componentRef}/tests/{cwe} | Updates a single test to a component.
*TestsApi* | [**productsRefComponentsComponentRefTestsTestTypeUploadPost**](TestsApi.md#productsRefComponentsComponentRefTestsTestTypeUploadPost) | **POST** /products/{ref}/components/{componentRef}/tests/{testType}/upload | Imports test results from different sources to a component
*TestsApi* | [**productsRefTestsTestTypeUploadPost**](TestsApi.md#productsRefTestsTestTypeUploadPost) | **POST** /products/{ref}/tests/{testType}/upload | Imports test results from different sources to a product.
*ThreatsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsPost**](ThreatsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats | Creates a new threat in a library.
*ThreatsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut**](ThreatsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/countermeasures | Associates a countermeasure to a threat in a risk pattern.
*ThreatsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut**](ThreatsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses | Associates weakness to a threat in a risk pattern.
*ThreatsApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](ThreatsApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*ThreatsApi* | [**productsRefThreatsGet**](ThreatsApi.md#productsRefThreatsGet) | **GET** /products/{ref}/threats | Gets a list of all threats of a product
*TokenApi* | [**usersUsernameTokenPost**](TokenApi.md#usersUsernameTokenPost) | **POST** /users/{username}/token | Generates a user API token
*UseCasesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesPost**](UseCasesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases | Creates new use case in a library.
*UseCasesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut**](UseCasesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/countermeasures | Associates a countermeasure to a threat in a risk pattern.
*UseCasesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut**](UseCasesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses | Associates weakness to a threat in a risk pattern.
*UseCasesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](UseCasesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*UsersApi* | [**businessunitsBusinessUnitNameUsersDelete**](UsersApi.md#businessunitsBusinessUnitNameUsersDelete) | **DELETE** /businessunits/{businessUnitName}/users | Unassign a list of users from a business unit
*UsersApi* | [**businessunitsBusinessUnitNameUsersGet**](UsersApi.md#businessunitsBusinessUnitNameUsersGet) | **GET** /businessunits/{businessUnitName}/users | List users from a business unit
*UsersApi* | [**businessunitsBusinessUnitNameUsersPut**](UsersApi.md#businessunitsBusinessUnitNameUsersPut) | **PUT** /businessunits/{businessUnitName}/users | Assigns users to a business unit
*UsersApi* | [**businessunitsBusinessUnitNameUsersUserDelete**](UsersApi.md#businessunitsBusinessUnitNameUsersUserDelete) | **DELETE** /businessunits/{businessUnitName}/users/{user} | Removes a user from a business unit
*UsersApi* | [**groupsGroupUsersDelete**](UsersApi.md#groupsGroupUsersDelete) | **DELETE** /groups/{group}/users | Unassign a list of users from a group
*UsersApi* | [**groupsGroupUsersGet**](UsersApi.md#groupsGroupUsersGet) | **GET** /groups/{group}/users | List users from a group
*UsersApi* | [**groupsGroupUsersPut**](UsersApi.md#groupsGroupUsersPut) | **PUT** /groups/{group}/users | Assigns users to a group
*UsersApi* | [**groupsGroupUsersUserDelete**](UsersApi.md#groupsGroupUsersUserDelete) | **DELETE** /groups/{group}/users/{user} | Removes a user from a group
*UsersApi* | [**productsRefUsersDelete**](UsersApi.md#productsRefUsersDelete) | **DELETE** /products/{ref}/users | Unassigns a list of users from a product.
*UsersApi* | [**productsRefUsersGet**](UsersApi.md#productsRefUsersGet) | **GET** /products/{ref}/users | List all users assigned to a product
*UsersApi* | [**productsRefUsersPut**](UsersApi.md#productsRefUsersPut) | **PUT** /products/{ref}/users | Assigns users to a product.
*UsersApi* | [**productsRefUsersUserDelete**](UsersApi.md#productsRefUsersUserDelete) | **DELETE** /products/{ref}/users/{user} | Unassigns a user from a product
*UsersApi* | [**usersGet**](UsersApi.md#usersGet) | **GET** /users | List of all Users.
*UsersApi* | [**usersPost**](UsersApi.md#usersPost) | **POST** /users | Creates a new user
*UsersApi* | [**usersUsernameDelete**](UsersApi.md#usersUsernameDelete) | **DELETE** /users/{username} | Deletes a user
*UsersApi* | [**usersUsernameGet**](UsersApi.md#usersUsernameGet) | **GET** /users/{username} | Get all the information of a user
*UsersApi* | [**usersUsernameTokenPost**](UsersApi.md#usersUsernameTokenPost) | **POST** /users/{username}/token | Generates a user API token
*WeaknessesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut**](WeaknessesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses | Associates weakness to a threat in a risk pattern.
*WeaknessesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut**](WeaknessesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefUsecasesUseCaseRefThreatsThreatRefWeaknessesWeaknessRefCountermeasuresPut) | **PUT** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/usecases/{useCaseRef}/threats/{threatRef}/weaknesses/{weaknessRef}/countermeasures | Associates a countermeasure to a weakness in a risk pattern.
*WeaknessesApi* | [**librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost**](WeaknessesApi.md#librariesLibraryRefRiskpatternsRiskPatternRefWeaknessesPost) | **POST** /libraries/{libraryRef}/riskpatterns/{riskPatternRef}/weaknesses | Creates a new weakness in a risk pattern
*WeaknessesApi* | [**productsRefWeaknessesGet**](WeaknessesApi.md#productsRefWeaknessesGet) | **GET** /products/{ref}/weaknesses | Gets a list of all weaknesses of a product
*WeaknessesApi* | [**productsRefWeaknessesTestStateGet**](WeaknessesApi.md#productsRefWeaknessesTestStateGet) | **GET** /products/{ref}/weaknesses/{test_state} | Gets a list of all weaknesses of a product filtered by test state


## Documentation for Models

 - [ArchitectureDiagram](ArchitectureDiagram.md)
 - [AssignGroupsProductRequestBody](AssignGroupsProductRequestBody.md)
 - [AssignUserGroupRequestBody](AssignUserGroupRequestBody.md)
 - [AssignUserGroupRequestBody1](AssignUserGroupRequestBody1.md)
 - [AssignUsersProductRequestBody](AssignUsersProductRequestBody.md)
 - [AssociateCountermeasureThreatLibraryRequestBody](AssociateCountermeasureThreatLibraryRequestBody.md)
 - [AssociateCountermeasureWeaknessLibraryRequestBody](AssociateCountermeasureWeaknessLibraryRequestBody.md)
 - [AssociateWeaknessThreatLibraryRequestBody](AssociateWeaknessThreatLibraryRequestBody.md)
 - [CategoryComponent](CategoryComponent.md)
 - [Component](Component.md)
 - [ComponentAsset](ComponentAsset.md)
 - [ComponentControl](ComponentControl.md)
 - [ComponentDefinition](ComponentDefinition.md)
 - [ComponentDefinitionRiskPatterns](ComponentDefinitionRiskPatterns.md)
 - [ComponentTrustZone](ComponentTrustZone.md)
 - [ComponentUseCase](ComponentUseCase.md)
 - [ComponentUseCaseShort](ComponentUseCaseShort.md)
 - [ComponentUseCaseThreatShort](ComponentUseCaseThreatShort.md)
 - [ComponentWeakness](ComponentWeakness.md)
 - [ControlCommand](ControlCommand.md)
 - [ControlCommandStandards](ControlCommandStandards.md)
 - [CreateGroupRequestBody](CreateGroupRequestBody.md)
 - [CreateGroupRequestBody1](CreateGroupRequestBody1.md)
 - [CreateLibraryRequestBody](CreateLibraryRequestBody.md)
 - [CreateProduct](CreateProduct.md)
 - [CreateRiskPatternRequestBody](CreateRiskPatternRequestBody.md)
 - [CreateRoleRequestBody](CreateRoleRequestBody.md)
 - [CreateThreatLibraryRequestBody](CreateThreatLibraryRequestBody.md)
 - [CreateUseCaseLibraryRequestBody](CreateUseCaseLibraryRequestBody.md)
 - [CreateUserRequestBody](CreateUserRequestBody.md)
 - [CreateWeaknessLibraryRequestBody](CreateWeaknessLibraryRequestBody.md)
 - [DataFlow](DataFlow.md)
 - [DataFlowAssets](DataFlowAssets.md)
 - [Error](Error.md)
 - [Group](Group.md)
 - [Implementation](Implementation.md)
 - [InlineResponse200](InlineResponse200.md)
 - [InlineResponse2001](InlineResponse2001.md)
 - [InlineResponse201](InlineResponse201.md)
 - [InlineResponse2011](InlineResponse2011.md)
 - [LibrarieslibraryRefriskpatternsriskPatternRefusecasesuseCaseRefthreatsRiskRating](LibrarieslibraryRefriskpatternsriskPatternRefusecasesuseCaseRefthreatsRiskRating.md)
 - [Library](Library.md)
 - [LibraryControl](LibraryControl.md)
 - [LibraryThreat](LibraryThreat.md)
 - [LibraryUseCase](LibraryUseCase.md)
 - [LibraryWeakness](LibraryWeakness.md)
 - [Product](Product.md)
 - [ProductAccessType](ProductAccessType.md)
 - [ProductAsset](ProductAsset.md)
 - [ProductAssetClassification](ProductAssetClassification.md)
 - [ProductSetting](ProductSetting.md)
 - [ProductShort](ProductShort.md)
 - [ProductShortGroups](ProductShortGroups.md)
 - [ProductShortUsers](ProductShortUsers.md)
 - [ProductTrustZone](ProductTrustZone.md)
 - [ProductsrefcomponentscomponentReftestscweControl](ProductsrefcomponentscomponentReftestscweControl.md)
 - [ProductsrefcomponentscomponentReftestscweSource](ProductsrefcomponentscomponentReftestscweSource.md)
 - [Question](Question.md)
 - [Reference](Reference.md)
 - [RiskCount](RiskCount.md)
 - [RiskPattern](RiskPattern.md)
 - [RiskRating](RiskRating.md)
 - [RiskSummary](RiskSummary.md)
 - [Standard](Standard.md)
 - [SupportedStandard](SupportedStandard.md)
 - [Test](Test.md)
 - [TestCommand](TestCommand.md)
 - [TestSource](TestSource.md)
 - [Threat](Threat.md)
 - [ThreatControl](ThreatControl.md)
 - [ThreatNameAndRef](ThreatNameAndRef.md)
 - [ThreatShort](ThreatShort.md)
 - [ThreatWeakness](ThreatWeakness.md)
 - [Udt](Udt.md)
 - [UnassignGroupsProductRequestBody](UnassignGroupsProductRequestBody.md)
 - [UnassignUsersProductRequestBody](UnassignUsersProductRequestBody.md)
 - [UnassingUsersGroupRequestBody](UnassingUsersGroupRequestBody.md)
 - [UnassingUsersGroupRequestBody1](UnassingUsersGroupRequestBody1.md)
 - [UpdateGroupRequestBody](UpdateGroupRequestBody.md)
 - [UpdateGroupRequestBody1](UpdateGroupRequestBody1.md)
 - [UpdateProduct](UpdateProduct.md)
 - [UpdateStatusCountermeasureRequestBody](UpdateStatusCountermeasureRequestBody.md)
 - [UpdateStatusTestRequestBody](UpdateStatusTestRequestBody.md)
 - [User](User.md)
 - [UserDetailed](UserDetailed.md)
 - [WeaknessNameAndRef](WeaknessNameAndRef.md)
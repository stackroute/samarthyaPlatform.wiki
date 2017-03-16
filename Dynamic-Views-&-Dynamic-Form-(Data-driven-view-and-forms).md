## Data driven dynamic component
**Objective**: Create a component, which can be easily extensible for different type of elements (content) of views, yet keeping a standard user interface

Below components & directives make the data driven and generic set of components (family). 

These are independent of Samarth and can be re-usable in any Angular.io web app, hence there will not be any assumption, reference to Samarth in these family of components 

Module Name: `sam-dyna-component`

- `sam-dyna-view` : Renders data read only view, used for displaying data
- `sam-dyna-form` : Renders data as Form input, used for create/edit or modify
- `sam-dyna-element-directive` : Encapsulates all possible HTML Elements as Material components, element will be rendered as one of these, based on the config data supplied
- `sam-dyna-element-service` : Handles fetching data for the view from source (server) and supplies to the component
- `sam-dyna-element-form-service` : Handles fetching data for the view from source (server) and supplies to the component as form group consisting form controls/element
- `sam-dyna-element-base` : Standardises the format or structure in which the view & form config data has to be passed
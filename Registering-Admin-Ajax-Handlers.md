1. Create your callable function in a php file under src/resources/Settings/AjaxHandlers

**Example**

    return function() {

    }

2. require_once in your newly created php file into the InitializeAjaxHandlers (Main class) and add it the $adminAjaxHandlers list
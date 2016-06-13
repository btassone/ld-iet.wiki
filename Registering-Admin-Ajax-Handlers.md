Create your callable function in a php file under src/resources/Settings/AjaxHandlers

**Example:**

    use CorduroyBeach\Whatever\Whatever;

    return function() {
        // Code goes here...
    }

require_once in your newly created php file into the InitializeAjaxHandlers (Main class) and add it the $adminAjaxHandlers list

    $importAjaxCb = require_once(LD_IET_AJAX_HANDLERS . "ImportAjaxHandler.php");

	self::getAdminAjaxHandlers()[] = new AdminAjaxHandler('ImportAjaxHandler', $importAjaxCb);
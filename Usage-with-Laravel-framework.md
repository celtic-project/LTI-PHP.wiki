A PHP framework may offer its own mechanisms for handling responses to incoming HTTP requests.  Version 5 of this library offers greater abstraction for such elements to accommodate its use with other frameworks.  An implementation for Laravel is included; similar support for other framweworks can be added and feedback is welcome for recommendations of others to be included.  A suggested implementation of an LTI application using the Laravel framework is provided below.

## An LTI tool with the Laravel framework

This example is based on Laravel 13.

### Overview

To add LTI support to a Laravel applications involves the following steps:

* install this Library
* define a Laravel-specific LTI tool class
* add a controller to handle incoming LTI-related HTTP requests
* add routes to direct the framework to the code for each LTI endpoint
* add exceptions to the verification of CSRF tokens

In particular, the code should:

* override the session client to use the Laravel methods
* override the cookie client to use the Laravel methods
* redirect log messages to the Laravel log file (optional)
* define an Exception class to allow the controller to manage the response to LTI HTTP requests

### Installation

Load this library via the composer.json file:

```
"require": {
  ...
  "celtic/lti": "^5.4"
}
```

To minimise issues with third-party cookies, the use of HTTPS with the following environment settings is recommended:

```
SESSION_SECURE_COOKIE=true
SESSION_SAME_SITE=None
SESSION_PARTITIONED_COOKIE=true
```

### Routes

A route must be defined for handling the incoming LTI messages (e.g. `/lti`).  When using an LTI service, a route is also required for the tool's public key (e.g. `/lti/jwks`).  These should be added to the file containing the web routes (typically `routes/web.php`):

```
Route::match(['get', 'post'], '/lti', [LtiController::class, 'ltiMessage']);
Route::get('/lti/jwks', [LtiController::class, 'getJWKS']);
```

In the above example, the routes are defined by methods in the `LtiController` class.

### CSRF token exceptions

Add exceptions for the LTI routes in the middleware section of the `bootstrap/app.php` file:

```
$middleware->validateCsrfTokens(except:
    [
        'lti',
        'lti/jwks'
    ]
);
```

### Controller

Define the controller for the routes (see above); for example `app/Http/Controllers/LtiController.php`:

```
namespace App\Http\Controllers;

use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\DB;
use App\Models\Tool;
use ceLTIc\LTI;
use ceLTIc\LTI\Jwt\Jwt;
use ceLTIc\LTI\Util;
use ceLTIc\LTI\Session;
use ceLTIc\LTI\Cookie;
use ceLTIc\LTI\Enum\LogLevel;
use ceLTIc\LTI\DataConnector\DataConnector;

class LtiController extends Controller
{

  public function __construct()
  {
    Util::$logLevel = LogLevel::tryFrom(intval(env('LTI_LOG_LEVEL', '0')));  // Set logging level
    Util::setloggerClient(Log::getLogger());  // Redirect logs to Laravel log file
    Session\Session::setSessionClient(new Session\LaravelSessionClient());  // Use Laravel methods for accessing user session
    Cookie\Cookie::setCookieClient(new Cookie\LaravelCookieClient());  // Use Laravel cookie methods for accessing user cookies
    $dbTableNamePrefix = config('database.connections.' . $connection_name . '.prefix', '');  // Define data connector for LTI tables
    $connection_name = config('database.default');
    $pdo = DB::connection($connection_name)->getPdo();
    $dataConnector = DataConnector::getDataConnector($pdo, $dbTableNamePrefix, 'pdo');
    Tool::$defaultTool = new Tool($dataConnector);  // Create the Laravel LTI tool object (see below)
  }

  public function ltiMessage()  // Handle an incoming LTI message
  {
    $tool = Tool::$defaultTool;
    try {
      $tool->handleRequest();
      return response('');
    } catch (\Exception $e) {
      if ($e->getCode() < 400) {
        $redirectUrl = $tool->getRedirectUrl();
        $output = $tool->getOutput();
        if (!empty($redirectUrl)) {
          if (str_contains($redirectUrl, '://')) {  // Redirect to URL
            return redirect()->away($redirectUrl);
          } elseif (!str_starts_with($redirectUrl, '/')) {  // Redirect to named route
            return redirect()->route($redirectUrl);
          } else {  // Redirect to path
            return redirect($redirectUrl);
          }
        } elseif (!empty($output)) {
          return response($output);
        }
      } else {
        abort($e->getCode(), $e->getMessage());
      }
    }
  }

  public function getJWKS()  // Return the public key
  {
    $tool = Tool::$defaultTool;
    $jwt = Jwt::getJwtClient();
    return $jwt::getJWKS($tool->rsaKey, $tool->signatureMethod, $tool->kid);
  }

}
```

The above example assumes that a logging level is defined in the `.env` file; this can be changed as needed.  The permitted values for this setting are:

* `0`: no logging
* `1`: log errors only
* `2`: log error and information messages
* `3`: log all messages

as defined by the `ceLTIc\LTI\Enum\LogLevel` class.

### LTI tool object

The library defines a `Tool` object for managing the integration of LTI into a tool.  A Laravel-specific instance of this class can be defined as follows:

```
namespace App\Models;

use ceLTIc\LTI;
use ceLTIc\LTI\DataConnector\DataConnector;
use ceLTIc\LTI\Session\Session;

class Tool extends LTI\Tool
{

  /**
   * Class constructor
   *
   * @param DataConnector|null $dataConnector  A data connector object
   */
  public function __construct(?DataConnector $dataConnector = null)
  {
    parent::__construct($dataConnector);
    $this->onExitExceptionClass = '\\Exception';  // Override handling of HTTP response
    $this->signatureMethod = env('LTI_SIGNATURE_METHOD', 'RS256');  // Set default signature method
    $this->kid = env('LTI_KID', 'lti-tool');  // Set ID for public key (only required when using LTI services)
    $this->rsaKey = env('LTI_PRIVATE_KEY', '');  // Set private key in PEM format (only required when using LTI services)
    $this->requiredScopes = explode(',', env('LTI_REQUIRED_SCOPES', ''));  Set service scopes used by tool (only required when using LTI services)
  }

  /**
   * Process a valid launch request
   *
   * @return void
   */
  protected function onLaunch(): void
  {
    $session = Session::getSessionClient();  // Save any required data from the incoming message for later use
    $session->setItem('authenticated', true);
    $session->setItem('resource_link_id', $this->resourceLink->getRecordId());
    $this->redirectUrl = '/tool-main';  // Set the redirection to the main application page
  }

}
```

When an application uses LTI services, the following parameters must be defined:

* public key ID
* private key
* service scopes

The above example assumes these are defined in the application's `.env` file, but this can be changed as preferred.  Leaving the service scopes empty will cause the application to request a new access token from the LTI platform for requests to each different service being used; defining them up front can reduce this overhead.

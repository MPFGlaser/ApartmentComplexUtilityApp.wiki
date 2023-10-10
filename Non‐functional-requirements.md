This project must meet a few non-functional requirements, defined in the project pitch presented in the first few weeks of this semester.

- The platform must be able to handle 200.000 concurrent requests to the login
endpoint and respond within 500 milliseconds.
- The platform must be able to scale to more containers to cater to increased demand.
When that demand drops to lower levels, the extra containers must be spun down
again.
- The frontend must allow for at least 2 languages (English and Dutch) to be chosen
from. This must change all UI elements to have localized content.
- Each build of the platform must undergo automated end-to-end, unit, and
integration testing.
- The platform must be GDPR-compliant.
- The platform must be able to still function if a non-critical component goes offline.
An example of a non-critical component would be the reservation service. An
example of a critical component would be the authentication service. Function is
defined as that the critical services do not rely upon non-critical services to function.
- The platform must comply with all OWASP Top-10 recommendations.
- The platform must be able to automatically recover from crashes caused by bugs.
Such crashes should be reduced as much as feasible within the constraints of time
and money.
- The platform must be intuitive and easy to use for non-technical people. This will be
tested by having non-software-engineer friends and family test the application under
supervision.
- The platform must be built in a way such that, to add a new service, only minor
change
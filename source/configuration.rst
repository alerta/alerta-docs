.. _configuration:

Configuration
=============

The following settings are configured on the Alerta server. For ``alerta``
CLI configuration options see the :ref:`command-line reference <cli>` and for
Web UI configuration options see the :ref:`web UI reference <webui>`.

The configuration file uses standard python syntax for setting variables.
The default settings (defined in :file:`settings.py`) **should not** be modified
directly.

To change any of these settings create a configuration file that overrides
these default settings. The default location for the server configuration
file is ``/etc/alertad.conf`` however the location itself can be overridden
by using a environment variable :envvar:`ALERTA_SVR_CONF_FILE`.

For example, to set the blackout period default duration to 1 day (ie. 86400
seconds)::

    $ export ALERTA_SVR_CONF_FILE=~/.alertad.conf
    $ echo "BLACKOUT_DURATION = 86400" >$ALERTA_SVR_CONF_FILE

Config File Settings
--------------------

.. contents::
   :local:

.. _general settings:

General Settings
~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    DEBUG = True
    SECRET_KEY = 'changeme'
    BASE_URL = '/api'
    DASHBOARD_URL = 'https://alerta.example.com'
    USE_PROXYFIX = False

.. index:: DEBUG, SECRET_KEY, BASE_URL, DASHBOARD_URL, USE_PROXYFIX

``DEBUG``
    debug mode for increased logging (default is ``False``)
``SECRET_KEY``
    a unique, randomly generated sequence of ASCII characters.
``BASE_URL``
    if API served on a path or behind a proxy use it to fix relative links (no default)
``DASHBOARD_URL``
    URL of the web UI, used to build the links in e-mail verification and
    password reset e-mails. If it is not set, the server refuses to send
    those e-mails (no default)
``USE_PROXYFIX``
    if API served behind SSL terminating proxy (default is ``False``)

.. _logging settings:

Logging Settings
~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    LOG_HANDLERS = ['file']
    LOG_FILE = '/var/log/alertad.log'
    LOG_MAX_BYTES = 5*1024*1024  # 5 MB
    LOG_BACKUP_COUNT = 2
    LOG_FORMAT = 'verbose'

or

.. code:: python

    LOG_HANDLERS = ['console']
    LOG_FORMAT = '%(asctime)s - %(name)s - %(levelname)s - %(message)s'

.. index:: LOG_CONFIG_FILE, LOG_HANDLERS, LOG_FILE, LOG_LEVEL, LOG_MAX_BYTES, LOG_BACKUP_COUNT
.. index:: LOG_FORMAT, LOG_FACILITY, LOG_METHODS

``LOG_CONFIG_FILE``
    full path to logging configuration file in `dictConfig format`_ (`default logging config`_)
``LOG_HANDLERS``
    list of log handlers eg. ``console``, ``file``, ``wsgi`` (default is ``console``)
``LOG_FILE``
    full path to write rotating server log file if ``LOG_HANDLERS`` set to ``file`` (default is :file:`alertad.log`)
``LOG_LEVEL``
    only log messages with log severity level or higher (default is ``WARNING``)
``LOG_MAX_BYTES``
    maximum size of log file before rollover (default is 10 MB)
``LOG_BACKUP_COUNT``
    number of rollover files before older files are deleted (default is 2)
``LOG_FORMAT``
    log file formatter name (ie. ``default``, ``simple``, ``verbose``, ``json``, ``syslog``) or any valid Python `log format string`_
``LOG_FACILITY``
    syslog logging facility if ``LOG_FORMAT`` is set to ``syslog``  (default is ``local7``)
``LOG_METHODS``
    only log listed HTTP methods eg. 'GET', 'POST', 'PUT', 'DELETE' (default is all HTTP methods)

.. _dictConfig format: https://docs.python.org/2/library/logging.config.html#logging.config.dictConfig
.. _default logging config: https://github.com/alerta/alerta/blob/master/alerta/utils/logging.py#L46
.. _log format string: https://docs.python.org/3/library/logging.html

.. _api settings:

API Settings
~~~~~~~~~~~~

**Example**

.. code:: python

    ALARM_MODEL='ALERTA'
    DEFAULT_PAGE_SIZE = 200
    HISTORY_LIMIT = 10
    HISTORY_ON_VALUE_CHANGE = False  # do not log if only value changes

.. index:: ALARM_MODEL, DEFAULT_PAGE_SIZE, HISTORY_LIMIT, HISTORY_ON_VALUE_CHANGE

``ALARM_MODEL``
    set to ``ISA_18_2`` to use experimental `ANSI/ISA 18.2 alarm model`_ (default is ``ALERTA``)
``DEFAULT_PAGE_SIZE``
    maximum number of alerts returned in a single query (default is ``50`` items)
``HISTORY_LIMIT``
    number of history entries for each alert before old entries are deleted (default is ``100`` entries)
``HISTORY_ON_VALUE_CHANGE``
    create history entry for duplicate alerts if value changes (default is ``True``)

.. _`ANSI/ISA 18.2 alarm model`: https://www.isa.org/standards-and-publications/isa-publications/intech-magazine/white-papers/pas-understanding-and-applying-ansi-isa-18-2-alarm-management-standard/

.. _search settings:

Search Settings
~~~~~~~~~~~~~~~

**Example**

.. code:: python

    DEFAULT_FIELD = 'text'

.. index:: DEFAULT_FIELD

``DEFAULT_FIELD``
    search default field when no field given when using :ref:`query string syntax <query_string_syntax>` (default is ``text``)

.. _database settings:

Database Settings
~~~~~~~~~~~~~~~~~

There is a choice of either Postgres or MongoDB as the backend database.

.. note::
    Development first began using MongoDB and then Postgres support was
    added later. At present, new features are tested against Postgres
    first and then ported to MongoDB. Both backends have extensive tests
    to ensure they are functionally equivalent however there a still
    minor differences in how each implements some search features.

The database is defined using the standard database connection URL formats. Many
database configuration options are supported as connection URL parameters.

**Postgres Example**

.. code:: python

    DATABASE_URL = 'postgresql://other@localhost/otherdb?connect_timeout=10&application_name=myapp'
    DATABASE_NAME = 'monitoring'

See `Postgres connection strings`_ for more information.

.. _Postgres connection strings: https://www.postgresql.org/docs/9.6/static/libpq-connect.html

**MongoDB Example**

.. code:: python

    DATABASE_URL = 'mongodb://db1.example.net,db2.example.net:2500/?replicaSet=test&connectTimeoutMS=300000'
    DATABASE_NAME = 'monitoring'
    DATABASE_RAISE_ON_ERROR = False  # creating tables & indexes manually

See `MongoDB connection strings`_ for more information.

.. _MongoDB connection strings: https://docs.mongodb.org/v3.0/reference/connection-string/#standard-connection-string-format

.. index:: DATABASE_URL, DATABASE_NAME, DATABASE_RAISE_ON_ERROR, DATABASE_SCHEMA

``DATABASE_URL``
    database connection string (default is ``mongodb://localhost:27017/monitoring``)
``DATABASE_NAME``
    database name can be used to override database in connection string (no default)
``DATABASE_RAISE_ON_ERROR``
    terminate startup if database configuration fails (default is ``True``)
``DATABASE_SCHEMA``
    database schema for PostgreSQL (default is ``public``)

.. _bulk api settings:

Bulk API Settings
~~~~~~~~~~~~~~~~~

The bulk API requires a Celery backend and can be used to off-load
long-running tasks. (experimental)

**Example Redis Task Queue**

.. code:: python

    BULK_QUERY_LIMIT = 10000
    CELERY_BROKER_URL='redis://localhost:6379/0'
    CELERY_RESULT_BACKEND='redis://localhost:6379/0'

.. index:: BULK_QUERY_LIMIT, CELERY_BROKER_URL, CELERY_RESULT_BACKEND

``BULK_QUERY_LIMIT``
    limit the number of tasks in a single bulk query (default is ``100000``)
``CELERY_BROKER_URL``
    URL of Celery-supported broker (no default)
``CELERY_RESULT_BACKEND``
    URL of Celery-supported result backend (no default)

.. _auth settings:

Authentication Settings
~~~~~~~~~~~~~~~~~~~~~~~

If enabled, authentication provides additional benefits beyond just security,
such as auditing, and features like the ability to assign and watch alerts.

**Example**

.. code:: python

    AUTH_REQUIRED = True
    ADMIN_USERS = ['admin@alerta.io', 'devops@example.com']
    DEFAULT_ADMIN_ROLE = 'ops'
    ADMIN_ROLES = ['ops', 'devops', 'coolkids']
    USER_DEFAULT_SCOPES = ['read', 'write:alerts']
    CUSTOMER_VIEWS = True

.. index:: AUTH_REQUIRED, ADMIN_USERS, DEFAULT_ADMIN_ROLE, ADMIN_ROLES
.. index:: DEFAULT_USER_ROLE, USER_ROLES, USER_DEFAULT_SCOPES
.. index:: DEFAULT_GUEST_ROLE, GUEST_ROLES, GUEST_DEFAULT_SCOPES
.. index:: CUSTOM_SCOPES, DELETE_SCOPES, CUSTOMER_VIEWS, ALLOW_READONLY, READONLY_SCOPES

``AUTH_REQUIRED``
    users must authenticate when using web UI or command-line tool (default ``False``)
``ADMIN_USERS``
    email addresses or logins that are assigned the "admin" role
``DEFAULT_ADMIN_ROLE``
    default role name used by ``ADMIN_ROLES`` (default is ``admin``)
``ADMIN_ROLES``
    list of "roles" or "groups" that are assigned the "admin" role (default is a list containing the ``DEFAULT_ADMIN_ROLE``)

``DEFAULT_USER_ROLE``
``USER_ROLES``

``USER_DEFAULT_SCOPES``
    default permissions assigned to logged in users (default is ``['read', 'write']``)

``DEFAULT_GUEST_ROLE``
``GUEST_ROLES``

``GUEST_DEFAULT_SCOPES``
    default permissions assigned to guest users (default is ``['read:alerts']``)

``CUSTOM_SCOPES``
``DELETE_SCOPES``

``CUSTOMER_VIEWS``
    enable `multi-tenacy`_ based on ``customer`` attribute (default is ``False``)

``ALLOW_READONLY``
``READONLY_SCOPES``

.. _multi-tenacy: https://en.wikipedia.org/wiki/Multitenancy

.. _auth provider settings:

Auth Provider Settings
~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'basic'

.. index:: AUTH_PROVIDER

``AUTH_PROVIDER``
    valid authentication providers are ``basic``, ``ldap``, ``github``, ``openid``, ``saml2``,
    ``azure``, ``cognito``, ``gitlab``, ``google``, ``keycloak``,
    and ``cas``  (default is ``basic``)

.. note::
    Any authentication provider that is `OpenID Connect compliant`_ is supported. Set the
    ``AUTH_PROVIDER`` to ``openid`` and configure the required ``OIDC`` settings
    :ref:`below <oidc settings>`.

.. _basicauth settings:

Basic Auth Settings
~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'basic'
    BASIC_AUTH_REALM = 'Monitoring'
    SIGNUP_ENABLED = True
    ALLOWED_EMAIL_DOMAINS = ['alerta.io', 'example.com']

.. index:: BASIC_AUTH_REALM, SIGNUP_ENABLED, ALLOWED_EMAIL_DOMAINS

``BASIC_AUTH_REALM``
    BasicAuth authentication realm (default is ``Alerta``)
``SIGNUP_ENABLED``
    prevent self-service sign-up of new users via the web UI (default is ``True``)
``ALLOWED_EMAIL_DOMAINS``
    authorised email domains when using email as login (default is ``*``)

.. _ldap settings:

LDAP Auth Settings
~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'ldap'
    LDAP_URL = 'ldap://openldap:389'
    LDAP_DOMAINS = {
        'my-domain.com': 'cn=%s,dc=my-domain,dc=com'
    }

.. index:: LDAP_URL, LDAP_TIMEOUT, LDAP_BASEDN, LDAP_CACERT, LDAP_ALLOW_SELF_SIGNED_CERT
.. index:: LDAP_DOMAINS, LDAP_BIND_USERNAME, LDAP_BIND_PASSWORD, LDAP_USER_BASEDN
.. index:: LDAP_USER_FILTER, LDAP_USER_NAME_ATTR, LDAP_USER_EMAIL_ATTR
.. index:: LDAP_GROUP_BASEDN, LDAP_GROUP_FILTER, LDAP_GROUP_NAME_ATTR
.. index:: LDAP_DEFAULT_DOMAIN, LDAP_CONFIG, ALLOWED_LDAP_GROUPS

``LDAP_URL``
    URL of the LDAP server (no default)

    LDAP_TIMEOUT = -1  # seconds (-1=infinity)
    LDAP_BASEDN = ''
    LDAP_CACERT = ''  # Path to CA certificate to verify LDAPS connection against

``LDAP_ALLOW_SELF_SIGNED_CERT``
    (default is ``False``)

``LDAP_DOMAINS``
    dictionary of LDAP domains and LDAP search filters (no default)

    LDAP_BIND_USERNAME = ''  # required if using LDAP_SEARCH_QUERY eg. uid=admin,ou=users,dc=domain,dc=com
    LDAP_BIND_PASSWORD = ''  # required if using LDAP_BIND_USERNAME
    LDAP_USER_BASEDN = ''  # BASEDN for user search (default: LDAP_BASEDN)
    LDAP_USER_FILTER = ''  # eg. (cn={username})
    LDAP_USER_NAME_ATTR = 'cn'  # eg. cn or displayName
    LDAP_USER_EMAIL_ATTR = 'mail'  # eg. mail or email
    LDAP_GROUP_BASEDN = ''  # BASEDN for group search (default: LDAP_BASEDN)
    LDAP_GROUP_FILTER = ''  # eg. (&(member={userdn})(objectClass=group))
    LDAP_GROUP_NAME_ATTR = 'dn'  # eg. dn, memberOf, or cn
    LDAP_DEFAULT_DOMAIN = ''  # if set allows users to login with bare username
    LDAP_CONFIG = {}  # type: Dict[str, Any]
    ALLOWED_LDAP_GROUPS = ['*']

.. _oidc settings:

OpenID Connect Auth Settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'openid'
    OIDC_ISSUER_URL = 'https://accounts.example.com/.well-known/openid-configuration'
    OAUTH2_CLIENT_ID = '1234567890.apps.example.com'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    OIDC_VERIFY_TOKEN = False
    ALLOWED_OIDC_ROLES = ['admin', 'operator']
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: OAUTH2_CLIENT_ID, OAUTH2_CLIENT_SECRET, OIDC_ISSUER_URL, OIDC_AUTH_URL
.. index:: OIDC_TOKEN_AUTH_METHODS, OIDC_LOGOUT_URL, OIDC_VERIFY_TOKEN
.. index:: OIDC_ROLE_CLAIM, OIDC_GROUP_CLAIM, ALLOWED_OIDC_ROLES, ALLOWED_EMAIL_DOMAINS
.. index:: OIDC_LINK_USER_EMAIL

``OAUTH2_CLIENT_ID``
    client ID used by OpenID and OAuth2 providers (required)
``OAUTH2_CLIENT_SECRET``
    client secret used by OpenID and OAuth2 providers (required)
``OIDC_ISSUER_URL``
    issuer URL also known as Discovery Document is used to auto-discover
    all necessary auth endpoints for an OIDC client (required)
``OIDC_AUTH_URL``
    authorization endpoint URL, auto-discovered from OIDC issuer URL if not explicitly set (default is ``None``)
``OIDC_TOKEN_AUTH_METHODS``
    list of token auth methods in order of preference (``client_secret_basic``, ``client_secret_post``, ``client_secret_jwt``)
``OIDC_LOGOUT_URL``
    end session endpoint URL, auto-discovered from OIDC issuer URL if not explicitly set (default is ``None``)
``OIDC_VERIFY_TOKEN``
    (default is ``False``)
``OIDC_ROLE_CLAIM``
    JWT claim name whose value is used in role mapping (default is ``roles``)
``OIDC_GROUP_CLAIM``
    JWT claim name whose value is used in customer mapping (default is ``groups``)
``ALLOWED_OIDC_ROLES``
    allow list of acceptable roles (default is ``*``)
``ALLOWED_EMAIL_DOMAINS``
    authorised email domains when using email as login (default is ``*``)
``OIDC_LINK_USER_EMAIL``
    if using federated IdP link user accounts by verified email addresses (default is ``True``)

.. _OpenID Connect compliant: https://openid.net/developers/certified/#OPServices

.. _saml settings:

SAML 2.0 Auth Settings
~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'saml2'
    SAML2_ENTITY_ID = 'https://alerta.example.com'
    SAML2_METADATA_URL = 'https://idp.example.com/saml2/metadata'
    SAML2_USER_NAME_FORMAT = '{givenName} {surname}'
    SAML2_EMAIL_ATTRIBUTE = 'emailAddress'
    ALLOWED_SAML2_GROUPS = ['alerta-admins', 'alerta-operators']
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: SAML2_ENTITY_ID, SAML2_METADATA_URL, SAML2_USER_NAME_FORMAT, SAML2_EMAIL_ATTRIBUTE
.. index:: SAML2_CONFIG, ALLOWED_SAML2_GROUPS

``SAML2_ENTITY_ID``
    (no default)
``SAML2_METADATA_URL``
    (no default)
``SAML2_USER_NAME_FORMAT``
    Python format string which will be rendered to user's name using SAML
    attributes. See :ref:`saml2_auth` (default is ``'{givenName} {surname}'``)
``SAML2_EMAIL_ATTRIBUTE``
    (default is ``'emailAddress'``)
``SAML2_CONFIG``
    ``pysaml2`` configuration ``dict``. See :ref:`saml2_auth` (no default)
``ALLOWED_SAML2_GROUPS``
    list of authorised groups a user must belong to. See :ref:`saml2_auth` for
    details (default is ``*``)
``ALLOWED_EMAIL_DOMAINS``
    authorised email domains when using email as login (default is ``*``)

.. _azure settings:

Azure Active Directory Auth Settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AZURE_TENANT = 'common'
    OAUTH2_CLIENT_ID = 'd8de5642-52e5-480e-abab-9db88e9e341f'
    OAUTH2_CLIENT_SECRET = 'a7Xx6eV~-4XUjycF.-9Lxw53N46G.L_raO'
    ALLOWED_EMAIL_DOMAINS = 'example.com'
    ADMIN_USERS = 'admin@example.com'

.. index:: AZURE_TENANT

``AZURE_TENANT``
    "common", "organizations", "consumers" or tenant ID (defalt is ``common``)

.. _cognito settings:

Amazon Cognito Auth Settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'cognito'
    AWS_REGION = 'us-east-1'
    COGNITO_USER_POOL_ID = 'us-east-1_AbCdEfGhI'
    COGNITO_DOMAIN = 'my-alerta-app'
    OAUTH2_CLIENT_ID = '1a2b3c4d5e6f7g8h9i0j'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: AWS_REGION, COGNITO_USER_POOL_ID, COGNITO_DOMAIN

``AWS_REGION``
    AWS region (default is ``us-east-1``)
``COGNITO_USER_POOL_ID``
    (required)
``COGNITO_DOMAIN``
    (required)

.. _github settings:

GitHub Auth Settings
~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'github'
    GITHUB_URL = 'https://github.com'
    OAUTH2_CLIENT_ID = 'f7b68efc0e8e0dde0e0a'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    ALLOWED_GITHUB_ORGS = ['my-org']
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: GITHUB_URL, ALLOWED_GITHUB_ORGS

``GITHUB_URL``
    API URL for public or privately run GitHub Enterprise server (default is ``https://github.com``)
``GITHUB_ROLE_CLAIM``
    GitHub attribute used in role mapping (default is ``teams``)
``GITHUB_GROUP_CLAIM``
    GitHub attribute used in customer mapping (default is ``organizations``)
``ALLOWED_GITHUB_ORGS``
    authorised GitHub organisations a user must belong to (default is ``*``)

.. _gitlab settings:

GitLab Auth Settings
~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'gitlab'
    GITLAB_URL = 'https://gitlab.com'
    OAUTH2_CLIENT_ID = 'e52ef0a1abcdef1234567890'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    ALLOWED_GITLAB_GROUPS = ['my-group']
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: GITLAB_URL, ALLOWED_GITLAB_GROUPS

``GITLAB_URL``
    API URL for public or privately run GitLab server (default is ``https://gitlab.com``)
``ALLOWED_GITLAB_GROUPS``
    authorised GitLab groups a user must belong to (default is ``*``)

.. _google settings:

Google Auth Settings
~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'google'
    OAUTH2_CLIENT_ID = '123456789012-abc123def456ghi789.apps.googleusercontent.com'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    ALLOWED_EMAIL_DOMAINS = ['example.com']

.. index:: OAUTH2_CLIENT_ID, OAUTH2_CLIENT_SECRET, ALLOWED_EMAIL_DOMAINS

``OAUTH2_CLIENT_ID``
    client ID required by OAuth2 providers (no default)
``OAUTH2_CLIENT_SECRET``
    client secret required by OAuth2 providers (no default)
``ALLOWED_EMAIL_DOMAINS``
    authorised email domains when using email as login (default is ``*``)

.. _keycloak settings:

Keycloack Auth Settings
~~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'keycloak'
    KEYCLOAK_URL = 'https://keycloak.example.com'
    KEYCLOAK_REALM = 'master'
    OAUTH2_CLIENT_ID = 'alerta-ui'
    OAUTH2_CLIENT_SECRET = 'ABCDefgh1234'
    ALLOWED_KEYCLOAK_ROLES = ['alerta-admin', 'alerta-operator']

.. index:: KEYCLOAK_URL, KEYCLOAK_REALM, ALLOWED_KEYCLOAK_ROLES

``KEYCLOAK_URL``
    Keycloak website URL when using Keycloak as OAuth2 provider (no default)
``KEYCLOAK_REALM``
    Keycloak realm when using Keycloak as OAuth2 provider (no default)
``ALLOWED_KEYCLOAK_ROLES``
    list of authorised roles a user must belong to (no default)

.. _cas settings:

CAS Auth Settings
~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROVIDER = 'cas'
    CAS_SERVER = 'https://cas.example.com'
    CAS_VALIDATE_ROUTE = '/serviceValidate'

.. index:: CAS_SERVER, CAS_VALIDATE_ROUTE, CAS_ROLE_CLAIM, CAS_GROUP_CLAIM, CAS_RESPONSE_TYPE

``CAS_SERVER``
    CAS server URL (no default)
``CAS_VALIDATE_ROUTE``
    CAS ticket validation route (default is ``/serviceValidate``)
``CAS_ROLE_CLAIM``
    CAS attribute name to use for role mapping (default is ``roles``)
``CAS_GROUP_CLAIM``
    CAS attribute name to use for customer mapping (default is ``groups``)
``CAS_RESPONSE_TYPE``
    CAS response format. ``AUTO`` tries JSON first then XML. Valid values are
    ``AUTO``, ``JSON``, ``XML`` (default is ``AUTO``)

.. _apikey settings:

API Key & Bearer Token Settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. index:: TOKEN_EXPIRE_DAYS, API_KEY_EXPIRE_DAYS

``TOKEN_EXPIRE_DAYS``
    number of days a web UI bearer token is valid (default is ``14`` days)
``API_KEY_EXPIRE_DAYS``
    number of days an API key is valid (default is ``365`` days)

.. _hmacauth settings:

HMAC Auth Settings
~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    HMAC_AUTH_CREDENTIALS = [
        # {
        #     'id': '',  # access key id  => $ uuidgen | tr '[:upper:]' '[:lower:]'
        #     'key': '',  # secret key => $ date | md5 | base64
        #     'algorithm': 'sha256'  # valid hmac algorithm eg. sha256, sha384, sha512
        # }
    ]  # type: List[Dict[str, Any]]

.. index:: HMAC_AUTH_CREDENTIALS

``HMAC_AUTH_CREDENTIALS``
    list of HMAC credential dicts with ``id``, ``key`` and ``algorithm`` keys for machine-to-machine auth (no default)

.. _proxy auth settings:

Proxy Auth Settings
~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    AUTH_PROXY = True
    AUTH_PROXY_USER_HEADER = 'X-Proxy-User'
    AUTH_PROXY_ROLES_HEADER = 'X-Proxy-Roles'

.. index:: AUTH_PROXY, AUTH_PROXY_USER_HEADER, AUTH_PROXY_ROLES_HEADER, AUTH_PROXY_ROLES_SEPARATOR, AUTH_PROXY_AUTO_SIGNUP

``AUTH_PROXY``
    enable authentication via reverse proxy headers (default is ``False``)
``AUTH_PROXY_USER_HEADER``
    HTTP header that contains the authenticated username (default is ``X-Proxy-User``)
``AUTH_PROXY_ROLES_HEADER``
    HTTP header that contains the user's roles (default is ``X-Proxy-Roles``)
``AUTH_PROXY_ROLES_SEPARATOR``
    separator character for roles in the proxy header (default is ``,``)
``AUTH_PROXY_AUTO_SIGNUP``
    automatically create users from proxy headers on first login (default is ``True``)

.. _audit settings:

Audit Log Settings
~~~~~~~~~~~~~~~~~~

Audit events can be logged locally to the standard application log (which
could also help with general debugging) or forwarded to a HTTP endpoint
using a POST.

**Example**

.. code:: python

    AUDIT_TRAIL = ['admin', 'write', 'auth']
    AUDIT_LOG = True  # log to Flask application logger
    AUDIT_LOG_REDACT = True
    AUDIT_LOG_JSON = False
    AUDIT_URL = 'https://listener.logz.io:8071/?token=TOKEN'

.. index:: AUDIT_TRAIL, AUDIT_LOG, AUDIT_LOG_REDACT, AUDIT_LOG_JSON, AUDIT_URL

``AUDIT_TRAIL``
    audit trail for ``admin``, ``write`` or ``auth`` changes. (default is ``['admin']``)
``AUDIT_LOG``
    enable audit logging to configured application log file (default is ``False``)
``AUDIT_LOG_REDACT``
    redact sensitive data before logging (default is ``True``)
``AUDIT_LOG_JSON``
    log alert data as JSON object (default is ``False``)
``AUDIT_URL``
    forward audit logs to HTTP POST URL (no default)

.. _CORS settings:

CORS Settings
~~~~~~~~~~~~~

**Example**

.. code:: python

    CORS_ORIGINS = [
        'http://localhost',
        'http://localhost:8000',
        r'https?://\w*\.?local\.alerta\.io:?\d*/?.*'  # => http(s)://*.local.alerta.io:<port>
    ]

.. index:: CORS_ORIGINS

``CORS_ORIGINS``
    URL origins that can access the API for Cross-Origin Resource Sharing (CORS)

.. _severity settings:

Severity Settings
~~~~~~~~~~~~~~~~~

The severities and their order are customisable to fit with the environment
in which Alerta is deployed.

**Example**

.. code:: python

    SEVERITY_MAP = {
        'critical': 1,
        'warning': 4,
        'indeterminate': 5,
        'ok': 5,
        'unknown': 9
    }
    DEFAULT_NORMAL_SEVERITY = 'ok'  # 'normal', 'ok', 'cleared'
    DEFAULT_PREVIOUS_SEVERITY = 'indeterminate'

    COLOR_MAP = {
        'severity': {
            'critical': 'red',
            'warning': '#1E90FF',
            'indeterminate': 'lightblue',
            'ok': '#00CC00',
            'unknown': 'silver'
        },
        'text': 'black'
    }

.. index:: SEVERITY_MAP, DEFAULT_NORMAL_SEVERITY, DEFAULT_INFORM_SEVERITY, DEFAULT_PREVIOUS_SEVERITY, COLOR_MAP

``SEVERITY_MAP``
    dictionary of severity names and levels
``DEFAULT_NORMAL_SEVERITY``
    severity to be assigned to new alerts (default is ``normal``)
``DEFAULT_INFORM_SEVERITY``
    severity that are auto-deleted during housekeeping (default is ``informational``)
``DEFAULT_PREVIOUS_SEVERITY``
    previous severity to be assigned to new alerts (default is ``indeterminate``)
``COLOR_MAP``
    dictionary of severity colors, text and highlight color

.. _timeout settings:

Timeout Settings
~~~~~~~~~~~~~~~~

Alert timeouts are important for housekeeping and heartbeat timeouts
are important for generating alerts from stale heartbeats.

**Example**

.. code:: python

    ALERT_TIMEOUT = 43200  # 12 hours
    HEARTBEAT_TIMEOUT = 7200  # 2 hours
    HEARTBEAT_MAX_LATENCY

.. index:: ALERT_TIMEOUT, HEARTBEAT_TIMEOUT, HEARTBEAT_MAX_LATENCY, ACK_TIMEOUT, SHELVE_TIMEOUT

``ALERT_TIMEOUT``
    timeout period for alerts (default is ``86400`` seconds, ``0`` = do not timeout)
``HEARTBEAT_TIMEOUT``
    timeout period for heartbeats (default is ``86400`` seconds)
``HEARTBEAT_MAX_LATENCY``
    stale heartbeat threshold in milliseconds (default is ``2000`` ms)
``ACK_TIMEOUT``
    timeout period for unacknowledging alerts in ack'ed status (default is ``0`` ie. do not auto-unack)
``SHELVE_TIMEOUT``
    timeout period for unshelving alerts in shelved status (default is ``7200`` seconds, ``0`` = do not auto-unshelve)

.. _housekeeping settings:

Housekeeping Settings
~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    DELETE_EXPIRED_AFTER = 12  # hours
    DELETE_INFO_AFTER = 0  # do not delete informational alerts

.. index:: DELETE_EXPIRED_AFTER, DELETE_INFO_AFTER

``DELETE_EXPIRED_AFTER``
    time period before deleting expired alerts (default is ``7200`` seconds ie. 2 hours, ``0`` = do not delete)
``DELETE_INFO_AFTER``
    time period before deleting informational alerts (default is ``43,200`` seconds ie. 12 hours, ``0`` = do not delete)

.. note:: Ensure to set ``DEFAULT_INFORM_SEVERITY`` to the "informational" severity that should be deleted.

.. _email settings:

Email Settings
~~~~~~~~~~~~~~

If email verification is enabled then emails are sent to users when they
sign up via BasicAuth. They must click on the provided link to verify their
email address before they can login.

The links in verification and password reset e-mails are built from
``DASHBOARD_URL``, which must be set to the URL of the web UI.

**Example**

.. code:: python

    EMAIL_VERIFICATION = True
    DASHBOARD_URL = 'https://alerta.example.com'
    SMTP_HOST = 'smtp.example.com'
    MAIL_FROM = 'noreply@alerta.io'

.. index:: EMAIL_VERIFICATION, SMTP_HOST, SMTP_PORT, MAIL_LOCALHOST, SMTP_STARTTLS, SMTP_USE_SSL, SSL_KEY_FILE, SSL_CERT_FILE, MAIL_FROM, SMTP_USERNAME, SMTP_PASSWORD

``EMAIL_VERIFICATION``
    enforce email verification of new users (default is ``False``)
``SMTP_HOST``
    SMTP host of mail server (default is ``smtp.gmail.com``)
``SMTP_PORT``
    SMTP port of mail server (default is ``587``)
``MAIL_LOCALHOST``
    mail server to use in HELO/EHLO command (default is ``localhost``)
``SMTP_STARTTLS``
    SMTP connection in TLS (Transport Layer Security) mode. All SMTP commands
    that follow will be encrypted (default is ``True``)
``SMTP_USE_SSL``
    used for situations where SSL is required from the beginning of the
    connection and using ``SMTP_STARTTLS`` is not appropriate (default is ``False``)
``SMTP_SKIP_SSL_VERIFY``
    skip SSL certificate verification for SMTP connections (default is ``False``)
``SSL_KEY_FILE``
    a PEM formatted private key file for the SSL connection(no default)
``SSL_CERT_FILE``
    a PEM formatted certificate chain file for the SSL connection (no default)
``MAIL_FROM``
    valid email address from which emails are sent (no default)
``SMTP_USERNAME``
    application-specific username, if different to MAIL_FROM user (no default)
``SMTP_PASSWORD``
    application-specific password for ``MAIL_FROM`` or ``SMTP_USERNAME`` (no default)

.. _webui settings:

Web UI Settings
~~~~~~~~~~~~~~~

The following settings are specific to the web UI and are not used by the server.

**Example**

.. code:: python

    SITE_LOGO_URL = 'http://pigment.github.io/fake-logos/logos/vector/color/fast-banana.svg'
    DATE_FORMAT_SHORT_TIME = 'HH:mm'
    DATE_FORMAT_MEDIUM_DATE = 'EEE d MMM HH:mm'
    DATE_FORMAT_LONG_DATE = 'd/M/yyyy h:mm:ss.sss a'
    DEFAULT_AUDIO_FILE = '/audio/Bike Horn.mp3'
    COLUMNS = ['severity', 'status', 'lastReceiveTime', 'duplicateCount',
            'customer', 'environment', 'service', 'resource', 'event', 'value', 'text']
    SORT_LIST_BY = 'lastReceiveTime'
    ACTIONS = ['createIssue', 'updateIssue']
    DEFAULT_FONT = {
        'font-family': '"B612", "Fira Code", sans-serif',
        'font-size': '22px',
        'font-weight': 600  # 400=normal, 700=bold
    }
    GOOGLE_TRACKING_ID = 'UA-44644195-5'
    AUTO_REFRESH_INTERVAL = 30000  # 30s

.. index:: SITE_LOGO_URL, DATE_FORMAT_SHORT_TIME, DATE_FORMAT_MEDIUM_DATE, DATE_FORMAT_LONG_DATE
.. index:: DEFAULT_AUDIO_FILE, COLUMNS, SORT_LIST_BY, DEFAULT_FILTER, DEFAULT_FONT, ACTIONS
.. index:: GOOGLE_TRACKING_ID, AUTO_REFRESH_INTERVAL

``SITE_LOGO_URL``
    URL of company logo to replace "alerta" in navigation bar (no default)
``DATE_FORMAT_SHORT_TIME``
    format used for time in columns eg. ``09:24`` (default is ``HH:mm``)
``DATE_FORMAT_MEDIUM_DATE``
    format used for dates in columns eg. ``Tue 9 Oct 09:24`` (default is ``EEE d MMM HH:mm``) 
``DATE_FORMAT_LONG_DATE``
    format used for date and time in detail views eg. ``9/10/2018 9:24:03.036 AM`` (default is ``d/M/yyyy h:mm:ss.sss a``) 
``DEFAULT_AUDIO_FILE``
    make sound when new alert arrives. must exist on client at relative path eg. ``/audio/Bike Horn.mp3`` (no default)
``COLUMNS``
  user defined columns and column order for alert list view (default is standard web console column order)
``SORT_LIST_BY``
    to sort by newest use ``lastReceiveTime`` or oldest use ``-createTime``. minus means reverse (default is ``lastReceiveTime``)
``DEFAULT_FILTER``
    default alert list filter as query filter (default is ``{'status':['open','ack']}``)
``CLIPBOARD_TEMPLATE``
    Jinja2-style template for the copy-to-clipboard button on alerts. Alert attributes
    are available as template variables eg. ``{{ resource }}: {{ event }}`` (default is empty string)
``DEFAULT_FONT``
    default ``font-family``, ``font-size`` and ``font-weight`` (default is ``Sintony``, ``13px``, ``500``)
``ACTIONS``
    adds buttons to web console for operators to trigger custom actions against alert (no default)
``GOOGLE_TRACKING_ID``
    used by the web UI to send tracking data to Google Analytics (no default)
``AUTO_REFRESH_INTERVAL``
    interval at which the web UI refreshes alert list (default is ``5000`` milliseconds)

.. _asi settings:

Alert Status Indicator Settings
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    ASI_SEVERITY = [
        'critical', 'major', 'minor', 'warning', 'indeterminate', 'informational'
    ]
    ASI_QUERIES = [
        {'text': 'Production', 'query': [['environment', 'Production']]},
        {'text': 'Development', 'query': [['environment', 'Development']]},
        {'text': 'Heartbeats', 'query': {'q': 'event:Heartbeat'}},
        {'text': 'Misc.', 'query': 'group=Misc'},
    ]

``ASI_SEVERITY``
    severity counts to include in status indicator (default is all non-normal)
``ASI_QUERIES``
    list of alert queries applied to filter status indicators (see example for default)

.. _plugin settings:

Plugin Settings
~~~~~~~~~~~~~~~~

Plugins are used to extend the behaviour of the Alerta server without
having to modify the core application. The default plugins are ``remote_ip``,
``reject``, ``heartbeat``, ``blackout`` and ``forwarder``. Additional built-in
plugins include ``escalate``, ``timeout`` and ``acked_by``. Other
plugins are available in the `contrib repo`_.

.. _contrib repo: https://github.com/alerta/alerta-contrib/tree/master/plugins

**Example**

.. code:: python

    PLUGINS = ['reject', 'blackout', 'slack']
    PLUGINS_RAISE_ON_ERROR = False  # keep processing other plugins if exception

.. index:: PLUGINS, PLUGINS_RAISE_ON_ERROR

``PLUGINS``
    list of enabled plugins (default ``['remote_ip', 'reject', 'heartbeat', 'blackout', 'forwarder']``)
``PLUGINS_RAISE_ON_ERROR``
    stop processing plugins if there is an exception (default is ``True``)

**Reject Plugin Settings**

Alerts can be rejected based on the ``origin`` or ``environment`` alert attributes. 

**Example**

.. code:: python

    ORIGIN_BLACKLIST = ['foo/bar$', '.*/qux']  # reject all foo alerts from bar, and everything from qux
    ALLOWED_ENVIRONMENTS = ['Production', 'Development', 'Testing']

.. index:: ORIGIN_BLACKLIST, ALLOWED_ENVIRONMENTS

``ORIGIN_BLACKLIST``
    list of alert origins blacklisted from submitting alerts. useful for rouge alert sources (no default)
``ALLOWED_ENVIRONMENTS``
    list of allowed environments. useful for enforcing discrete set of environments (default is ``['Production', 'Development']``)

.. note:: To disable the ``reject`` plugin simply remove it from the
    list of enabled plugins in the ``PLUGINS`` configuration setting
    to override the default.

**Blackout Plugin Settings**

Alerts can be suppressed based on alert attributes for arbitrary durations
known as "blackout periods". An alert received during a blackout period is
rejected, by default.

**Example**

.. code:: python

    BLACKOUT_DURATION = 7200  # 2 hours
    NOTIFICATION_BLACKOUT = True
    BLACKOUT_ACCEPT = ['normal', 'ok', 'cleared']

.. index:: BLACKOUT_DURATION, NOTIFICATION_BLACKOUT, BLACKOUT_ACCEPT

``BLACKOUT_DURATION``
    default period for an alert blackout (default is ``3600``)
``NOTIFICATION_BLACKOUT``
    instead of rejecting alerts received during blackout periods, set ``status``
    of alert to ``blackout`` and do not forward to plugins (default is ``False``)
``BLACKOUT_ACCEPT``
    used with ``NOTIFICATION_BLACKOUT`` if alerts with ``status`` of ``blackout``
    should still be closed by "ok" alerts (no default)

**Forwarder Plugin Settings**

Alerts and actions can be forwarded to other Alerta servers to create a
"federated" Alerta environment or forwarded to other systems.

**Example**

.. code:: python

    BASE_URL='https://primary.alerta.io'   # must match actual server name and port
    PLUGINS=['forwarder']
    FWD_DESTINATIONS = [
        ('https://secondary.alerta.io', {'username': 'user', 'password': 'pa55w0rd', 'timeout': 10}, ['alerts', 'actions']),  # BasicAuth
        # ('https://httpbin.org/anything', dict(username='foo', password='bar', ssl_verify=False), ['*']),
        ('https://tertiary.alerta.io', {
            'key': 'e3b8afc0-db18-4c51-865d-b95322742c5e',
            'secret': 'MDhjZGMyYTRkY2YyNjk1MTEyMWFlNmM3Y2UxZDU1ZjIK'
        }, ['actions']),  # Hawk HMAC
        ('https://backup.alerta.io', {'key': 'demo-key'}, ['delete']),  # API key
        ('https://failover.alerta.io', {'token': 'bearer-token'}, ['*']),  # Bearer token
    ]

.. index:: FWD_DESTINATIONS

``FWD_DESTINATIONS``
    list of remote hosts, authentication methods (BasicAuth, API key, HMAC or Bearer Token),
    and actions (see below) to forward (no default)

.. note:: Valid actions are ``*`` (all), ``alerts``, ``actions``, ``open``, ``assign``, ``ack``,
    ``unack``, ``shelve``, ``unshelve``, ``close``, and ``delete``

.. tip::
    
    To generate HMAC key and secret, it is useful to use UUID for key
    and base64 encoded string for secret so that they are visibly different::

        $ uuidgen | tr '[:upper:]' '[:lower:]'         <= create HMAC "key"
        58e7c66f-b990-4610-9496-60eb3c63339b
        $ date | md5 | base64                        <= create HMAC "secret"
        MzVlMzQ5NWYzYWE2YTgxYTUyYmIyNDY0ZWE2ZWJlYTMK

.. _webhook settings:

Webhook Settings
~~~~~~~~~~~~~~~~

**Example**

.. code:: python

    DEFAULT_ENVIRONMENT = 'Production'

.. index:: DEFAULT_ENVIRONMENT

``DEFAULT_ENVIRONMENT``
    default alert environment for webhooks, must be a member of ``ALLOWED_ENVIRONMENTS``

Environment Variables
---------------------

Some configuration settings are special because they can be overridden by
environment variables. This is to make deployment to different platforms
and managed environments such as Heroku, Kubernetes and AWS easier, or to
make use of managed Postgres or MongoDB services.

.. note:: Environment variables are read after configuration files so they
    will always override any other setting.

General Settings
~~~~~~~~~~~~~~~~

:envvar:`DEBUG`
    :ref:`see above <general settings>`
:envvar:`BASE_URL`
    :ref:`see above <general settings>`
:envvar:`USE_PROXYFIX`
    :ref:`see above <general settings>`
:envvar:`SECRET_KEY`
    :ref:`see above <general settings>`

Database Settings
~~~~~~~~~~~~~~~~~

:envvar:`DATABASE_URL`
    used by both Postgres and MongoDB for database connection strings.
    See :ref:`database settings`
:envvar:`DATABASE_NAME`
    database name can be used to override default database defined in ``DATABASE_URL``

MongoDB Settings
~~~~~~~~~~~~~~~~

.. deprecated:: 5.0
    Use :envvar:`DATABASE_URL` and :envvar:`DATABASE_NAME` instead.

:envvar:`MONGO_URI`
    used to override ``MONGO_URI`` config variable using the standard connection string format
:envvar:`MONGODB_URI`
    alternative name for ``MONGO_URI`` environment variable which is used by some managed services
:envvar:`MONGOHQ_URL`
    automatically set when using `Heroku MongoHQ`_ managed service
:envvar:`MONGOLAB_URI`
    automatically set when using `Heroku MongoLab`_ managed service
:envvar:`MONGO_PORT`
    automatically set when deploying `Alerta to a Docker`_ linked mongo container

.. _Heroku MongoHQ: https://devcenter.heroku.com/articles/mongohq
.. _Heroku MongoLab: https://devcenter.heroku.com/articles/mongolab
.. _Alerta to a Docker: https://github.com/alerta/docker-alerta

Authentication Settings
~~~~~~~~~~~~~~~~~~~~~~~

:envvar:`AUTH_REQUIRED`
    :ref:`see above <auth settings>`
:envvar:`AUTH_PROVIDER`
    :ref:`see above <auth settings>`
:envvar:`ADMIN_USERS`
    :ref:`see above <auth settings>`
:envvar:`SIGNUP_ENABLED`
    :ref:`see above <auth settings>`
:envvar:`CUSTOMER_VIEWS`
    :ref:`see above <auth settings>`
:envvar:`OAUTH2_CLIENT_ID`
    :ref:`see above <auth settings>`
:envvar:`OAUTH2_CLIENT_SECRET`
    :ref:`see above <auth settings>`
:envvar:`ALLOWED_EMAIL_DOMAINS`
    :ref:`see above <auth settings>`
:envvar:`AZURE_TENANT`
    :ref:`see above <auth settings>`
:envvar:`GITHUB_URL`
    :ref:`see above <auth settings>`
:envvar:`ALLOWED_GITHUB_ORGS`
    :ref:`see above <auth settings>`
:envvar:`GITLAB_URL`
    :ref:`see above <auth settings>`
:envvar:`ALLOWED_GITLAB_GROUPS`
    :ref:`see above <auth settings>`
:envvar:`KEYCLOAK_URL`
    :ref:`see above <auth settings>`
:envvar:`KEYCLOAK_REALM`
    :ref:`see above <auth settings>`
:envvar:`ALLOWED_KEYCLOAK_ROLES`
    :ref:`see above <auth settings>`
:envvar:`LDAP_BIND_PASSWORD`
    :ref:`see above <auth settings>`
:envvar:`OIDC_ISSUER_URL`
    :ref:`see above <auth settings>`
:envvar:`ALLOWED_OIDC_ROLES`
    :ref:`see above <auth settings>`

Sundry Settings
~~~~~~~~~~~~~~~

:envvar:`CORS_ORIGINS`
    :ref:`see above <CORS settings>`
:envvar:`MAIL_FROM`
    :ref:`see above <email settings>`
:envvar:`SMTP_PASSWORD`
    :ref:`see above <email settings>`
:envvar:`GOOGLE_TRACKING_ID`
    :ref:`see above <webui config>`

Housekeeping Settings
~~~~~~~~~~~~~~~~~~~~~

:envvar:`DELETE_EXPIRED_AFTER`
    :ref:`see above <housekeeping settings>`
:envvar:`DELETE_INFO_AFTER`
    :ref:`see above <housekeeping settings>`

Plugin & Webhook Settings
~~~~~~~~~~~~~~~~~~~~~~~~~

:envvar:`PLUGINS`
    :ref:`see above <plugin settings>`
:envvar:`BLACKOUT_DURATION`
    :ref:`see above <plugin settings>`
:envvar:`NOTIFICATION_BLACKOUT`
    :ref:`see above <plugin settings>`
:envvar:`BLACKOUT_ACCEPT`
    :ref:`see above <plugin settings>`
:envvar:`ORIGIN_BLACKLIST`
    :ref:`see above <plugin settings>`
:envvar:`ALLOWED_ENVIRONMENTS`
    :ref:`see above <plugin settings>`
:envvar:`DEFAULT_ENVIRONMENT`
    :ref:`see above <webhook settings>`

Dynamic Settings
----------------

Using the :ref:`management switchboard <metrics>` on the API some dynamic
settings can be switched on and off without restarting the Alerta server
daemon.

Currently, there is only one setting that can be toggled in this way and
it is the Auto-refresh allow switch.

Auto-Refresh Allow
~~~~~~~~~~~~~~~~~~

The Alerta Web UI will automatically referesh the list of alerts in the alert
console every 5 seconds.

If for whatever reason, the Alerta API is experiencing heavy load the
``auto_refresh_allow`` switch can be turned off and the Web UI will respect
that and switch to manual refresh mode. The Alerta web UI will start
auto-refereshing again if the ``auto_refresh_allow`` switch is turned back on.

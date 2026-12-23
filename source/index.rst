Alerta Release |release| documentation
================================================

The alerta monitoring system is a tool used to consolidate and de-duplicate
alerts from multiple sources for quick 'at-a-glance' visualisation. With
just one system you can monitor alerts from many other monitoring tools
on a single screen.

.. image:: _static/images/alerta-screen-shot-3.png

Alerta combines a JSON API :ref:`server <server>` for receiving, processing and
rendering alerts with a simple, yet effective :ref:`webui` and :ref:`command-line
tool <cli>`. There are numerous :ref:`integrations <integrations>` with popular_
monitoring_ tools_ and it is easy to add your own using the :ref:`API <api>`
directly, the :ref:`Python SDK <development>` or the same command-line tool to
:ref:`send alerts <cli_send>`. Access to the API and command-line tool can be
restricted using :ref:`API keys <api_keys>` and to the web console using
:ref:`Basic Auth <basic_auth>` or :ref:`OAuth2 <github_oauth2>` providers Google,
GitHub and GitLab.

.. _popular: https://www.pingdom.com
.. _monitoring: https://www.nagios.com
.. _tools: https://www.pagerduty.com

:ref:`Get started <quick_start>` today!

Demo Sites
----------

There is a public web console available for demonstration and testing:

- https://try.alerta.io (Google OAuth)

The web console is powered by a public API which can be used as a sandbox
for integration testing:

- https://alerta-api.fly.dev

The "API Explorer" can be used to query for and send alerts to the
public API server:

- https://explorer.alerta.io

The ``alerta`` command-line tool can also be used to generate alerts.
The required API key is ``demo-key``.

.. toctree::
   :caption: Basics
   :maxdepth: 2
   :hidden:

   quick-start
   server
   cli
   webui
   configuration
   authentication
   authorization
   deployment

.. toctree::
   :caption: Getting Started
   :maxdepth: 2
   :hidden:

   gettingstarted/tutorial-1-deploy-alerta
   gettingstarted/tutorial-2-housekeeping
   gettingstarted/tutorial-3-plugins
   gettingstarted/tutorial-4-alerts
   gettingstarted/tutorial-4-customisation
   gettingstarted/tutorial-5-blackouts
   gettingstarted/tutorial-6-auth
   gettingstarted/tutorial-7-cusomter-views
   gettingstarted/tutorial-8-integration-nagios
   gettingstarted/tutorial-8-integration-zabbix
   gettingstarted/tutorial-8-webhooks
   gettingstarted/tutorial-9-troubleshooting
   gettingstarted/tutorial-10-docker
   gettingstarted/tutorial-11-kubernetes

.. toctree::
   :caption: Extensions
   :maxdepth: 2
   :hidden:

   plugins
   integrations
   mcp
   webhooks
   customer-views
   federated

.. toctree::
   :caption: References
   :glob:
   :maxdepth: 2
   :hidden:

   design
   conventions
   development
   lifecycle
   Tutorials <tutorials>
   resources
   faq
   release-notes

.. toctree::
   :caption: API
   :glob:
   :maxdepth: 2
   :hidden:

   api/reference
   api/query-syntax
   api/alert
   api/heartbeat

.. toctree::
   :caption: Web UI
   :maxdepth: 2
   :hidden:

   webui/alerts
   webui/apikeys
   webui/authentication
   webui/blackouts
   webui/configuration
   webui/heartbeats
   webui/permissions
   webui/reports
   webui/settings
   webui/users

.. toctree::
   :caption: More
   :maxdepth: 2
   :hidden:

   about

Contribute
----------

* Core project: https://github.com/alerta/alerta
* Web UI: https://github.com/alerta/alerta-webui
* Python SDK: https://github.com/alerta/python-alerta-client
* Contributions and integrations: https://github.com/alerta/alerta-contrib
* Docker container: https://github.com/alerta/docker-alerta

Support
-------

* Slack: https://slack.alerta.dev
* :ref:`Frequently Asked Questions <faq>`
* Issue Tracker: https://github.com/alerta/alerta/issues

License
-------

This project is licensed under the Apache license, Version 2.0 .

Indices and tables
==================

* :ref:`genindex`
* :ref:`search`

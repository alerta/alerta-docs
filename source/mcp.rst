.. _mcp:

MCP Server
==========

.. versionadded:: 9.2

``alerta-mcp`` is a `Model Context Protocol`_ (MCP) server for the Alerta API.
It lets an LLM, through an MCP client, search and inspect alerts and, if you
allow it, act on them.

It is a client of the Alerta API, not part of the API server: it runs on the
same machine as the MCP client, talks to it over stdio, and calls the API with
an API key.

.. _Model Context Protocol: https://modelcontextprotocol.io

Installation
------------

Install the server with the ``mcp`` extra::

    $ pip install 'alerta-server[mcp]'

This adds the ``alerta-mcp`` command.

Configuration
-------------

``alerta-mcp`` is configured with environment variables:

.. index:: ALERTA_ENDPOINT, ALERTA_API_KEY, ALERTA_MCP_ALLOW

``ALERTA_ENDPOINT``
    URL of the Alerta API (default is ``http://localhost:8080``)
``ALERTA_API_KEY``
    API key used for every request (no default)
``ALERTA_MCP_ALLOW``
    tools to offer on top of the read-only ones, comma separated: ``write``,
    ``admin`` or both (default is read-only). An unknown value stops the server

Most MCP clients take a JSON configuration like this:

.. code-block:: json

    {
      "mcpServers": {
        "alerta": {
          "command": "alerta-mcp",
          "env": {
            "ALERTA_ENDPOINT": "https://alerta.example.com/api",
            "ALERTA_API_KEY": "<api-key>"
          }
        }
      }
    }

Tools
-----

The tools offered depend on ``ALERTA_MCP_ALLOW``. Read-only tools are marked
with the MCP ``readOnlyHint`` annotation.

+-----------+--------------------------------------------------------------------+
| Level     | Tools                                                              |
+===========+====================================================================+
| (always)  | ``search_alerts``, ``get_alert``, ``get_alert_history``,           |
|           | ``get_alert_notes``, ``get_alert_counts``, ``get_top_alerts``,     |
|           | ``get_environments``, ``get_services``, ``get_alert_tags``,        |
|           | ``list_blackouts``, ``list_heartbeats``, ``health_check``,         |
|           | ``get_status``                                                     |
+-----------+--------------------------------------------------------------------+
| ``write`` | ``create_alert``, ``action_alert``, ``tag_alert``,                 |
|           | ``untag_alert``, ``update_alert_attributes``, ``add_alert_note``,  |
|           | ``delete_alert``, ``create_blackout``, ``update_blackout``,        |
|           | ``delete_blackout``, ``send_heartbeat``, ``delete_heartbeat``,     |
|           | ``bulk_action_alerts``, ``bulk_tag_alerts``, ``bulk_delete_alerts``|
+-----------+--------------------------------------------------------------------+
| ``admin`` | users, groups, permissions, customers and API keys: list, create,  |
|           | update and delete. Includes ``write``                              |
+-----------+--------------------------------------------------------------------+

The server also provides these resources: ``alerta://alert/{alert_id}``,
``alerta://blackout/{blackout_id}``, ``alerta://heartbeat/{heartbeat_id}`` and
``alerta://config``.

Security
--------

Alert text, attributes and notes come from whoever can send alerts, and the
model reads them. Treat them as untrusted input that may try to steer the
model.

* Give the MCP server its own API key, with only the scopes it needs. The API
  enforces the key's scopes and customer whatever ``ALERTA_MCP_ALLOW`` says. A
  key with ``read`` scope is enough for the default read-only tools.
* Enable ``write`` or ``admin`` only when you need them, and prefer an MCP
  client that asks before it runs a tool that changes something.
* ``create_user`` and ``update_user`` do not take a password, and
  ``list_api_keys`` leaves out the key itself.

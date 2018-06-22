# Prerequisite

This page assumes you have installed the complete wildduck setup:
- wildduck IMAP/POP3 server
- zone-mta smtp server (outgoing emails)
- haraka and haraka-wildduck plugin (incoming emails)
- wildduck webmail interface (direct access to wildduck via REST api)
- mongodb for emails and attachment
- redis for communication between components (wildduck <-> haraka-wildduck <-> zone-mta) and also for multi-server setup

Via our `/setup/get_install.sh` script either on VPS or physical server (tested on ubuntu 16.04.4).
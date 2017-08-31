# Migrate Email Forwarders

```smalltalk
forwarders := oldServer emailListForwardersFor: hostString.
forwarders do: [ :e | newServer emailCopyForwarder: e ]
```
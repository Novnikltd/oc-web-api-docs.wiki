The Web API is a new REST based interface to key parts of the Opencinema Server business layer. It is available under the `/authenticate` URL of Opencinema API web servers.  

Authorization is done using the standard HTTP `Authorization` header. There are two authorization schemes, both of which use the same format for a set of Opencinema credentials:

`username:password`

For maximum compatibility with HTTP, authorization should be performed with HTTP Basic authorization , using Base64 encoded Opencinema credentials.

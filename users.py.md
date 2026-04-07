Provides functions to manage usernames and connect submissions with the user IDs that submitted them.

resolve_usernames() - takes array of user IDs and returns a dictionary with a username connected to each ID in the array.

_resolve_via_auth_server() - utility for resolve_usernames(), uses auth server to resolve.

_resolve_direct() - utility for resolve_usernames(), uses cursor to resolve.

enrich_submissions_with_usernames() - Adds user's username to each submission dictionary or anonymous if no account is being used.
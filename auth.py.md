Creates and checks user tokens to verify a user attempting to submit a solution to a problem server. Tokens are encoded with secrets.

generate_token() - takes a user's id and username to create a token.

verify_token() - takes a token and verifies the token belongs to a user.
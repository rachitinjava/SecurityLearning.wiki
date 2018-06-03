https://dev-448892.oktapreview.com/.well-known/openid-configuration?client_id=0oaex0w9otKef2pIS0h7

{
  "issuer": "https://dev-448892.oktapreview.com",
   "authorization_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/authorize",
  "token_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/token",
  "userinfo_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/userinfo",
  "registration_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/clients/0oaex0w9otKef2pIS0h7",
  "jwks_uri": "https://dev-448892.oktapreview.com/oauth2/v1/keys?client_id=0oaex0w9otKef2pIS0h7",
  "response_types_supported": [
    "code"
  ],
  "response_modes_supported": [
    "query",
    "fragment",
    "form_post",
    "okta_post_message"
  ],
  "grant_types_supported": [
    "authorization_code"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ],
  "scopes_supported": [
    "openid",
    "email",
    "profile",
    "address",
    "phone"
  ],
  "token_endpoint_auth_methods_supported": [
    "client_secret_basic"
  ],
  "claims_supported": [
    "iss",
    "ver",
    "sub",
    "aud",
    "iat",
    "exp",
    "jti",
    "auth_time",
    "amr",
    "idp",
    "nonce",
    "name",
    "nickname",
    "preferred_username",
    "given_name",
    "middle_name",
    "family_name",
    "email",
    "email_verified",
    "profile",
    "zoneinfo",
    "locale",
    "address",
    "phone_number",
    "picture",
    "website",
    "gender",
    "birthdate",
    "updated_at",
    "at_hash",
    "c_hash"
  ],
  "code_challenge_methods_supported": [
    "S256"
  ],
  "introspection_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/introspect",
  "introspection_endpoint_auth_methods_supported": [
    "client_secret_basic"
  ],
  "revocation_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/revoke",
  "revocation_endpoint_auth_methods_supported": [
    "client_secret_basic"
  ],
  "end_session_endpoint": "https://dev-448892.oktapreview.com/oauth2/v1/logout",
  "request_parameter_supported": true,
  "request_object_signing_alg_values_supported": [
    "HS256",
    "HS384",
    "HS512"
  ]
}
(user-administration-doc)=

# Administering user accounts

Only Administrator users can perform user administration tasks.

## Managing domains

Domains are the allowed email domains for accounts that can log in to the platform. An account's email address must use one of the configured domains. Most organizations have one unique domain, but others may have different domains for sub-organizations.

:::{note}
You must add a domain before you can add any users. The primary domain for your organization will be created during the Hyperview onboarding process.
:::

```{image} /user-guide/user-accounts/media/domains.png
:class: border-black
```

### Adding a new domain

1\. Go to *Domains → Add Domain*.
2\. Enter a valid corporate domain.

The page will refresh showing a confirmation message and the newly added domain.

### Removing a domain

You cannot remove a domain that has associated accounts. To remove such a domain, first delete or reassign the accounts that use it.

- Click the domain's *Remove* button.

A confirmation message will appear.

## Managing users

A "user", "account" or "user account" in Hyperview terminology refers to a profile created in the application for a human user. A user's role determines what application-wide actions the person can or cannot perform; further access restrictions can be applied from the *Access Controls* page of a given location, rack, or asset.

How many users you will need to create will depend on the number of employees in your organization who will need to access Hyperview. Some organizations prefer only to create a handful of users, while others might require all of their employees to be on the system.

Refer to the "User Roles" section in {ref}`user-accounts-doc` for an overview of Hyperview user roles. For information about user accounts for API clients, refer to the "Managing API Clients" section below.

### Adding a user

1. Go to *Users → Add User*.
2. Provide user details. Note that:

> - You **cannot** update a user's email address once the account has been created.
> - You will need to select a pre-existing domain for the email.
> - The password must be between 6-100 characters and have at least one uppercase letter, lowercase letter, digit, and symbol.
> - Assign a role as appropriate.
> - Select any existing groups that you want the user to belong to.

3. Click *Add*.

The page will refresh showing a confirmation message and the newly added user.

### Updating a user

1. Click the corresponding *Edit* button in the Users grid.
2. Update details as required and click *Save*.

A success message will appear, and the user details will be updated in the Users grid.

### Enforcing external login

You can force users to log into Hyperview using their **configured external login** (refer to "Managing external logins" in {ref}`my-account-doc`). Microsoft (via OpenID Connect) is the built-in external login provider. Administrators can also configure SAML 2.0 single sign-on; see "Configuring SAML single sign-on (SSO)" below.

To enforce external login for a user, turn on the External Login Required toggle in the user grid. Once this is turned on, the user can no longer access Hyperview using a username/password combination.

```{image} /user-guide/user-accounts/media/enforce_external_login.png
:class: border-black
```

:::{note}
Enforcing external login will cause the user's current Hyperview password to expire. If the External Login Required toggle is turned on and then turned off again, a password reset will be required to allow access via a username/password combination.
:::

### Locking and unlocking a user

You can lock a user account indefinitely. Locked users cannot access the application regardless of their login method (external login or using Hyperview username/password), authentication method (with or without 2FA), or group associations. You can unlock a user when you want to re-allow access.

- To lock an existing user, click the corresponding *Lock* button.
- To unlock a locked user, click the corresponding *Unlock* button.

A success message will appear, and the Lock/Unlock button for the user will be updated accordingly.

### Deleting a user

1. Click the corresponding *Delete* button in the Users grid.
2. Click *Delete* in the Delete User modal.

A success message will appear and the user will no longer be listed in the system. Deleting a user account will automatically remove it from any associated groups.

:::{note}
Locking or deleting an account is immediate, however, if the user is logged in when the action is performed it can take up to **300 seconds** for the action to take effect.
:::

### Performing bulk actions

You can perform bulk actions against selected user rows in the Users grid. The following bulk actions can be performed: Lock, Unlock, Add To Group, Remove From Group, Enable External Login Required, Disable External Login Required, Delete.

```{image} /user-guide/user-accounts/media/user_bulk.png
:class: border-black
```

:::{note}
Any non-applicable contexts, such as the fact that you cannot delete your own user account, will automatically be taken into consideration. For example, if you select and bulk-delete all existing user accounts, the other user accounts will get deleted, but yours will not.
:::

1. Select the checkboxes for the intended user rows.
2. Click *Bulk Actions*, and subsequently click the intended bulk action.

The bulk action will be performed, and the grid will refresh to reflect any changes.

### Sending a reset password email

To send a reset password email on behalf of another user, click the corresponding *Reset Password* in the grid.

A confirmation message will appear, and an auto-generated reset password email will be sent to the user's email address.

:::{tip}
Users can also send themselves reset password emails from the "Forgot your password?" page (Hyperview Log In page → *Forgot your password?*).
:::

:::{note}
Resetting a password will have no effect if external login is enforced.
:::

### Exporting data

You can click the *Export* button to export the grid in Excel (.xlsx) format. All grid data across all possible pages will get exported, as per the current column structure, sort order, and filters.

## Managing groups

A "group" in Hyperview terminology implies a group of users. The advantage of using groups is that you can associate groups with access policies (from *Settings* → *Access Policies*), which makes it a lot easier to configure asset-level access across a large number of people.

```{image} /user-guide/user-accounts/media/groups.png
:class: border-black
```

### Adding a new group

1. Go to *Groups → Add Group*.
2. Provide a Name and Description, then click *Add*.

A success message will appear, and the new group will be listed in the Groups grid.

### Updating a group

1. Click the corresponding *Edit* button in the Groups grid.
2. Update details as required and click *Save*.

A success message will appear, and the group details will be updated in the Groups grid.

### Deleting a group

You cannot delete groups that have associated users. As of Hyperview 1.5, you must first update each associated user account to remove the group association (refer to "Updating a user" above). After that:

1. Click the corresponding *Delete* button in the Groups grid.
2. Click *Delete* in the Delete Group modal.

A success message will appear, and the group will no longer be listed in the Groups grid.

(user-provisioning-doc)=
## User provisioning

You can auto-provision user accounts for users who sign in through an external identity provider — either Microsoft (Azure AD) or a SAML 2.0 identity provider. You map a domain to a default user role and default groups; matching users are provisioned automatically the first time they sign in with their external login, so you do not need to create their accounts manually.

For example, you can provision a domain for Data Center Managers who belong to groups called "DCM 1", "DCM 2", and "DCM 3". Corresponding users will be auto-provisioned the first time they sign in.

Unprovisioned users who do not belong to a configured domain will get an "Access Denied" error when they try to sign in with their external login credentials.

:::{note}
The domain must be a login domain (not an alias). For associated user accounts, the username must be the user's primary email address and use the same domain as the configured provisioning domain.
:::

```{image} /user-guide/user-accounts/media/user_provisioning.png
:class: border-black
```

### Adding a provisioning domain

1. Go to *User Provisioning → Add Domain*.
2. Select the Domain, then specify the Default Role and any (optional) Default Groups for auto-provisioned users.
3. Click *Add*.

A success message will appear, and the domain will be listed in the User Provisioning grid.

### Updating a provisioning domain

1. Click the corresponding *Edit* button in the User Provisioning grid.
2. Update details as required and click *Save*.

A success message will appear, and the domain details will be updated in the User Provisioning grid.

### Deleting a provisioning domain

1. Click the corresponding *Delete* button in the User Provisioning grid.
2. Confirm the deletion.

A success message will appear, and the domain will no longer be listed in the User Provisioning grid.

(configuring-saml-sso-doc)=

## Configuring SAML single sign-on (SSO)

Administrators can configure a SAML 2.0 compliant identity provider (IdP) for single sign-on. This is in addition to the built-in "Sign in with Microsoft" external login, which uses OpenID Connect.

Go to *SAML SSO Configuration* in the user management portal, under User Administration.

:::{important}
Hyperview does not support IdP-initiated SSO. Hyperview is compliant with NIST SP 800-63C at FAL2 (Federation Assurance Level 2), which requires federation transactions to be initiated by the application, and prohibits the application from accepting unsolicited authentication assertions. See <https://pages.nist.gov/800-63-4/sp800-63c.html#fal2>

Hyperview may appear in an IdP "launcher" or landing page listing available apps, but attempting to sign in via this flow will fail. Suppressing the application from appearing in the IdP launcher cannot be configured by Hyperview's metadata and is IdP-specific. In Entra ID, visibility is configured in the Enterprise Application object's Properties, with the "Visible to users?" toggle, which is enabled by default.
:::

```{image} /user-guide/user-accounts/media/saml_sso_configuration.png
:class: border-black
```

### Service provider details

Under *Data Export Method*, choose how to provide Hyperview's service provider data to your identity provider:

- **Manual** — copy the individual values into your identity provider:
  - Entity ID
  - Assertion Consumer Service URL
  - Sign on URL
  - Token Encryption Certificate (click *Download Certificate*)
- **Metadata file and Certificate** — a quick and easy way to configure SAML. If your identity provider supports it, import the exported file directly into the identity provider, then import the corresponding file generated by your identity provider back into Hyperview to finish the setup.

:::{note}
The Token Encryption Certificate serves two purposes when you configure your identity provider (IdP):

- **Request signing certificate** — depending on the identity provider, this may be called a SAML Certificate, an Authentication Certificate, or a similar name. Different identity providers use different names for this function.
- **SAML assertion encryption certificate** — also upload it to the assertion encryption configuration options section in your identity provider.
:::

### Identity provider details

1. Optionally enter a Provider Name (a friendly name such as "Azure Entra ID", "Okta", or "Ping Identity"). If left empty, the sign-in button will simply say "Sign in with SSO".
2. Provide your identity provider's SAML details using a Metadata URL, a Metadata File Upload, or Manual Configuration, then click *Submit*.
3. Optionally, use *Require SAML SSO Log In for Selected Domain* to enforce SAML SSO for a domain.
4. Click *Save*.

:::{important}
If you are using **Entra ID**, please refer to the {ref}`Microsoft Entra ID SAML Configuration Guide<entra-id-saml-configuration-doc>`.
:::

### Populating first and last names for provisioned users

When a user is auto-provisioned through SAML SSO (see {ref}`User provisioning<user-provisioning-doc>`), Hyperview sets the account's First Name and Last Name from attributes in the SAML assertion. If these fields are blank after a user's first sign-in, your identity provider is either not sending the name attributes or not sending them in the format Hyperview expects.

Configure your identity provider to include the following attributes in the SAML 2.0 Attribute Statement, each with `NameFormat` set to `urn:oasis:names:tc:SAML:2.0:attrname-format:basic`:

:::{list-table}
:header-rows: 1
:align: left
* - Hyperview field
  - SAML attribute name
* - First Name
  - `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname`
* - Last Name
  - `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname`
:::

Excerpt:

```xml
<saml:AttributeStatement>
  <saml:Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname"
                  NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:basic">
    <saml:AttributeValue xsi:type="xs:string">John</saml:AttributeValue>
  </saml:Attribute>
  <saml:Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname"
                  NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:basic">
    <saml:AttributeValue xsi:type="xs:string">Doe</saml:AttributeValue>
  </saml:Attribute>
</saml:AttributeStatement>
```

(managing-api-clients-doc)=
## Managing API clients

You can create user accounts for API clients, which let you programmatically integrate with Hyperview's RESTful APIs.

### Adding an API client account

1. In the user management portal, under User Administration click *API Clients → Add API Client*.
2. Provide values for Description, Role, and Access Policies. If you are unsure of which access policy to use for the API client, select Default.
3. Click *Add and Download Credentials*. A "client_credential.json" will be downloaded to your browser's default download location. A confirmation message will appear in Hyperview, and the API client will be listed.

```{image} /user-guide/user-accounts/media/addapiclient.png
:class: border-black
```

:::{note}
Please treat your API client credentials as you would for a human user, and store them in a safe place. The Client ID and Secret values **cannot** be modified after the API client has been created.
:::

### Deleting an API client account

- Click the *Delete* button on the intended row.

A confirmation message will appear.

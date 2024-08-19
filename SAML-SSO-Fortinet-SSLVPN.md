FortiGate SSLVPN with SAML to Entry ID


## Entra Licensing Requirements

Free / Business Basic / Business Standard is sufficient for SAML SSO without Entra ID P1+ licensing to authenticate against users.

NOTE
Microsoft Entra ID P1 or P2 for group-based assignment

## Pricing / Benefits
![](Screen%20Shot%202024-08-19%20at%2011.59.12%20AM.png)

## SAML SSO Enterprise Application Configuration

### Manage Microsoft Entra ID
![](image.png)<!-- {"width":271} -->

### Next click Enterprise Application in left hand menu
![](image%202.png)<!-- {"width":271} -->

### Click New Application
![](image%203.png)<!-- {"width":282} -->

### Search for FortiGate SSLVPN Application
![](image%204.png)<!-- {"width":282} -->![](image%205.png)<!-- {"width":384} -->

### Click Create; Then click setup single signon
![](image%206.png)<!-- {"width":668} -->

Next Select SAML
![](image%207.png)<!-- {"width":668} -->

You'll be presented with the SAML Set up page.
![](image%208.png)<!-- {"width":668} -->

Here you'll need to step through each of the sections and apply the configuration.

Click edit on step 1.
![](image%209.png)



---

On FortiGate Side.

Go to user & auth -> Single Sign-on.   We'll add our external IP ass the address and it will automatically create the Entity ID, Assertion (login), and logout service URLs based on our IP.  

The Entity, Assertion, and Logout URL information will be what we copy into the Azure SAML configuration.

![](image%2010.png)

---

Returning to Azure

First click add identifier and we'll copy the entity URL
![](image%2011.png)
![](image%2013.png)
Next copy the login URL aka Assertion Consumer Service URL
![](image%2012.png)
Next we'll copy the Sign on URL
![](image%2014.png)
Next we'll add the Logout URL
![](image%2015.png)

Once everything is entered we can click Save.
![](image%2016.png)

---

Back on the FortiGate we can now add the certificate that we're using with the SSLVPN for Azure and click Next
![](image%2017.png)

The next page we'll select Custom since we're not integrating with another Fortinet product such as FA

![](image%2018.png)

---

Now we'll need to return to Azure AD to gather the URLs / Certificate to be placed here.   The information is located at step 4 in the Azure guide.
![](image%2019.png)

The certificate requested here is for the IDP which is Azure and is located in step 3 of the Azure guide.  We'll want to download the Base64 version of the certificate.
![](image%2020.png)
---

Now we'll return to the FortiGate and click on the Certificate dropdown and select Import.  Next we'll select the certificate downloaded from azure.
![](image%2021.png)

---
In order to complete the user / group portion of additional attributes we'll need to return to Azure step 2 and we see that name is equal to user.userprincipalname
![](image%2022.png)

---
Returning to the FortiGate we set the value name as the attribute used to identify users and click submit.
![](image%2023.png)

Now we'll see the SSO setup under the Single Sign-on
![](image%2024.png)

Now we'll go to User Groups and map the single sign on we created to a local group to a remote group of Azure.
![](image%2025.png)

---

Back in Azure we need to add the user/group that you want to allow to authenticate.    Here it will pop up all the users you have in Entra AD

![](image%2026.png)
![](image%2027.png)


---

Now in our FortiClient we need to enable  SSO for VPN tunnel and use external browser as user-agent for SAML authentication.
![](image%2028.png)

Now we can login
![](image%2029.png)

It will pop-up to login to MS
![](image%2030.png)<!-- {"width":301} -->
![](image%2031.png)<!-- {"width":306} -->
![](image%2032.png)<!-- {"width":311} -->
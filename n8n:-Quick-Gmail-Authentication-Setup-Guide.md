 Table of Contents

1. [Summary](#Summary)
2. [Overview: What is n8n/ What is Gmail Authentication](#Overview)
3. [Prerequisites](#Prerequisites)
4. [How to set up n8n account](#How-to-set-up-n8n-account)
5. [How to set up Gmail authentication](#How-to-set-up-Gmail-Authentication)
6. [Prerequisites](#Prerequisites)

# Summary
n8n is a workflow automation tool used to automated business processes, build AI agents, and create automated workflows to lessen tedious manual tasks. In this section we will cover how to integrate GMAIL with n8n through API authentication so you can use gmail in your workflows. This will be an easy how to for project managers, developers, and business analysts. In the end, you will be able to ustilize Gmail in your n8n workflows.

## Overview
#### What is n8n?
* n8n is a no-code/ low-code workflow automation platform that connects to various systems and apps. It provides the ability to automate repetitive tasks through structured workflows which connects to various platforms through API and webhook integration.
* For example: You can connect Gmail to n8n to create an AI agent that reads and summarizes emails every day.

#### What is Gmail Authentication?
* Gmail Authentication is the process of granting n8n secure access to your Gmail account through an OAuth. By signing in through Google. you allow n8n to retrieve, send, and mangage email data on your behalf.
* OAuth means Open Authorization. It refers to the use of protocols to securely authenticate and authorize access to services.

## Prerequisites
Before you can get started, you need to ensure you have the following:
* Active Google account
* n8n account that is self-hosted through Hostinger (Easiest option)
* Basic understanding and knowledge of automated workflows.

## How to set up your n8n account
To set up your n8n account, go to [n8n.io](https://n8n.io/) and follow the steps below:
1. Click on "Get Started": 

<img width="1399" height="86" alt="Screen Shot 2026-03-17 at 3 17 58 PM" src="https://github.com/user-attachments/assets/9899cf48-957c-4ced-bdfe-6ef30e991c4f" />

2. Provide company email or add your own email address and click submit.

<img width="549" height="471" alt="Screen Shot 2026-03-17 at 3 25 58 PM" src="https://github.com/user-attachments/assets/d76a5177-3425-4edb-9108-624d04cdd91b" />

3. Provide verification code that you will receive via email.

<img width="572" height="623" alt="Screen Shot 2026-03-17 at 3 30 10 PM" src="https://github.com/user-attachments/assets/2721be98-55f1-49f4-a9b6-f8129302926a" />

4.Fill out the form to finish creating your account. Account name can be anything as long as the name is not taken.
<img width="526" height="782" alt="Screen Shot 2026-03-17 at 3 31 43 PM" src="https://github.com/user-attachments/assets/a60d6038-6ef3-4a02-89af-c9f539bf293c" />

5. Please answer the series of questions according you as an individual or your company. You can skip "Invite Friends" unless you have friends/colleagues to invite.
<img width="551" height="917" alt="Screen Shot 2026-03-17 at 3 34 28 PM" src="https://github.com/user-attachments/assets/a0f8146b-5b4d-466d-8eb7-f3351e2b76a7" />

6. Watch the introductory quick-start guide video and click on start automating.
<img width="937" height="779" alt="Screen Shot 2026-03-17 at 3 37 21 PM" src="https://github.com/user-attachments/assets/dae44270-3c7e-45b9-8669-2648abbd4e14" />

7. Your account is now set up for the free 14 day trial. Your interface should look like this. Click on start from scratch
<img width="1918" height="994" alt="Screen Shot 2026-03-17 at 3 39 15 PM" src="https://github.com/user-attachments/assets/46063268-1b9d-4645-9c2c-c56c15747f5b" />

## How to set up Gmail in n8n
After you have started building your workflow and need to add a Gmail node, n8n will ask for your credentials in order to have secure access to your email data.
You can pick from a series of Gmail nodes based on what you need your workflow to do. Below are the commonly used Gmail nodes:

| Gmail node | Purpose | 
--- | --- 
| Get message | This node allows your workflow to retrieve emails from your inbox |
| Send message | This node allows your workflow to send emails from your account to another email address|
| Reply to a message | This node allows your workflow to reply to an email from your inbox |
| Delete message | This node allows your workflow to delete an email from your inbox |

After you have selected one of these action nodes, n8n will ask to create a credential to securely have access to your data.

1. Under "Credential to connect with" click on the drop down and select "create credential".
<img width="466" height="232" alt="Screen Shot 2026-03-17 at 4 17 14 PM" src="https://github.com/user-attachments/assets/5e3a50ad-2383-4401-95af-83f016497798" />

2. Click on "Sign in with Google"
<img width="1196" height="384" alt="Screen Shot 2026-03-17 at 4 18 35 PM" src="https://github.com/user-attachments/assets/12dfa052-be97-426a-bbe1-d3d3a06e714c" />

3. Choose the email account you want to connect n8n to
<img width="1054" height="429" alt="Screen Shot 2026-03-17 at 4 19 36 PM" src="https://github.com/user-attachments/assets/bd41b12a-43cd-4fa3-8f8c-960fcba5a231" />

4. You will be asked to verify that it is you by either scanning a barcode, entering your passkey, or approving through YouTube.
<img width="1048" height="505" alt="Screen Shot 2026-03-17 at 4 20 56 PM" src="https://github.com/user-attachments/assets/7fa0f710-1abe-4aad-a905-ad7d445184eb" />

5. You will be asked if you want to allow n8n to have access to your Google account, check the checkbox, and click continue.
<img width="1030" height="795" alt="Screen Shot 2026-03-17 at 4 22 47 PM" src="https://github.com/user-attachments/assets/49bb5076-5af8-4678-be17-8450546983b2" />



6. Google account should be connected to n8n. Your confirmation will be this green banner that says "Account connected".
<img width="593" height="162" alt="Screen Shot 2026-03-17 at 4 24 12 PM" src="https://github.com/user-attachments/assets/47763997-1267-4abd-9ea9-b0f31499e5ef" />



7. Now that your Google account is connected, you can utilize different gmail nodes based on the action you want your workflow to perform.

## Conclusion

n8n is a powerful automation platform that enables users to create structured workflows by connecting to external services through webhooks and APIs. To integrate Gmail with n8n, secure access must be granted using OAuth authentication. Once configured, users can seamlessly automate email-related tasks within their workflows.
# @hcvision/n8n-nodes-iff

This is an n8n community node package. It lets you use the hc:VISION IFF services in your n8n workflows.

IFF is the form platform of [hc:VISION](https://hc-vision.de/). The services are installed on the customer's own infrastructure, so you need access to an existing IFF installation.

[n8n](https://n8n.io/) is a [fair-code licensed](https://docs.n8n.io/sustainable-use-license/) workflow automation platform.

[Installation](#installation)
[Operations](#operations)
[Credentials](#credentials)
[Usage](#usage)
[Compatibility](#compatibility)
[Resources](#resources)

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n community nodes documentation.

## Operations

- **IFF Selfservice Trigger**: starts a workflow when IFF Selfservice publishes an event, for example when a form has been completed. The node manages its webhook subscription while the workflow is active. The backend must be able to reach the n8n production webhook URL.

## Credentials

The node needs two credentials: **IFF API URLs** and **IFF Employee IAM**. The values depend on your installation, so ask its administrator.

### IFF API URLs

- **API Base URL**: the URL of the IFF API gateway. It must be reachable from n8n, and the IFF backend must be able to reach your n8n production webhook URL.
- **Health Check Path** and the **API Base Path** field are prefilled with the defaults of the IFF services. Change them only if your installation uses other paths.

### IFF Employee IAM

The IFF services authorize requests with OAuth2 tokens of the identity provider configured in your installation. The node signs in with OAuth2 client credentials, so the workflow can manage its webhook subscription while it runs unattended.

- **Client ID** and **Client Secret**: an OAuth2 client of that identity provider.
- **Access Token URL**: the token endpoint of the identity provider.
- **Scope**: the scopes below are prefilled. The client must be allowed to use them.

- `hcv:common:webhook`
- `hcv:common:webhook:read`
- `hcv:common:webhook:write`
- `hcv:iff:forms-admin:read`
- `hcv:iff:forms:read`
- `hcv:iff:forms:write`

## Usage

Start a workflow when a form has been completed:

1. Add the **IFF Selfservice Trigger** node to your workflow.
2. Select the credentials **IFF API URLs** and **IFF Employee IAM**.
3. Set **Trigger** to the event, for example **Form Completed**.
4. Activate the workflow. n8n registers the webhook subscription in IFF and removes it when the workflow is deactivated.

Where an operation offers **Simplify**, it limits the output to the most relevant fields. Disable it to receive the complete response.

## Compatibility

Built against hc:VISION IFF 3.0.0. Use a matching IFF installation.

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)
- [hc:VISION](https://hc-vision.de/)

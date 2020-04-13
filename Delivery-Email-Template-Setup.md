The [datadelivery.genome.duke.edu](https://datadelivery.genome.duke.edu/) website allows users to deliver DukeDS projects to other users. Deliveries can be created using either the [datadelivery.genome.duke.edu](https://datadelivery.genome.duke.edu/) website or the [ddsclient](https://github.com/Duke-GCB/DukeDSClient) command line tool. To facilitate delivery emails are sent to the users involved. These emails use templates to generate the content of the emails. The emails for one user are grouped into an email template set.
Please contact gcb-help@duke.edu so we can work with you to setup your email templates.

## email template variables
Email templates consist of a `subject` and a `body`. Both `subject` and `body` support including variables which will include dynamic content. A user can include the name of the project being delivered in the subject of an email. These variables will be surrounded by double curly brackets(braces). For example to include the project's name in a use would use `{{ project_name }}`. This text will be replaced with the actual project name before the email is sent.

| Variable Name | Description |
| ------------- | ------------|
| `project_name` | Name of the project in Duke Data Service |
| `recipient_name` | Full name of the user receiving the share or delivery | 
| `recipient_email` | Email address of the user receiving the share or delivery |
| `sender_email` | Email address of the user sending the share or delivery |
| `sender_name` | Full name of the user sending the share or delivery |
| `project_url` | URL of the project in Duke Data Service Web Portal |
| `accept_url` | URL where recipient can accept or decline project transfer (**delivery only**)
| `process_type` | State of the delivery (e.g. "accept" or "decline", **delivery status only**)
| `message` | Reason given by recipient if delivery was declined (**delivery status only**)
| `user_message` | Additional information supplied by the sender when creating the share or delivery (see below) |



## 'delivery' email template
When a delivery is created the recipient will receive an email that allows the recipient to accept the delivery.
This email template must include the URL to accept the delivery.
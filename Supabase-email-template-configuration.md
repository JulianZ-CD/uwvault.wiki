## In the authentication module of Supabase's dashboard, you can configure email templates.
![image](https://github.com/user-attachments/assets/9722710e-6fc1-4d15-b12d-99383bdc55e7)
What needs to be configured are the email templates for the Confirm Signup and Reset Password functionalities.
### Confirm signup
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Confirm Your Email</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.6;
      color: #1a1a1a;
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
      background-color: #f9fafb;
    }
    .container {
      background-color: white;
      border-radius: 8px;
      padding: 32px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    }
    .logo {
      margin-bottom: 24px;
      text-align: center;
    }
    .logo img {
      max-width: 150px;
      height: auto;
    }
    .button {
      display: inline-block;
      padding: 12px 24px;
      background-color: #2563eb;
      color: white !important;
      text-decoration: none;
      border-radius: 6px;
      font-weight: 500;
      margin: 24px 0;
      text-align: center;
      transition: background-color 0.2s;
    }
    .button:hover {
      background-color: #1d4ed8;
    }
    .link {
      color: #666;
      font-size: 14px;
      word-break: break-all;
    }
    .footer {
      margin-top: 32px;
      padding-top: 16px;
      border-top: 1px solid #e5e7eb;
      font-size: 14px;
      color: #666;
    }
    @media (max-width: 600px) {
      body {
        padding: 10px;
      }
      .container {
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="logo">
      <!-- If you have a logo image, you can use the following img tag -->
      <!-- <img src="logo-url" alt="UWVault Logo"> -->
      <h1 style="color: #2563eb; margin: 0;">UWVault</h1>
    </div>
    
    <h2 style="margin-bottom: 16px;">Welcome to UWVault!</h2>
    
    <p>Hello,</p>
    
    <p>Thank you for signing up for UWVault. To get started, please verify your email address by clicking the button below:</p>
    
    <p style="text-align: center;">
      <a href="{{ .ConfirmationURL }}" class="button">
        Verify Email Address
      </a>
    </p>
    
    <p style="color: #666; font-size: 14px;">If the button doesn't work, you can copy and paste this link into your browser:</p>
    <p class="link">
      {{ .ConfirmationURL }}
    </p>
    
    <div class="footer">
      <p style="margin: 8px 0;">If you didn't request this email, please ignore it.</p>
      <p style="margin: 8px 0;">This is an automated message, please do not reply.</p>
      <p style="margin: 8px 0;">
        Best regards,<br>
        The UWVault Team
      </p>
    </div>
  </div>
</body>
</html>
```

### Reset Password
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Reset Your Password</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.6;
      color: #1a1a1a;
      max-width: 600px;
      margin: 0 auto;
      padding: 20px;
      background-color: #f9fafb;
    }
    .container {
      background-color: white;
      border-radius: 8px;
      padding: 32px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
    }
    .logo {
      margin-bottom: 24px;
      text-align: center;
    }
    .logo img {
      max-width: 150px;
      height: auto;
    }
    .button {
      display: inline-block;
      padding: 12px 24px;
      background-color: #2563eb;
      color: white !important;
      text-decoration: none;
      border-radius: 6px;
      font-weight: 500;
      margin: 24px 0;
      text-align: center;
      transition: background-color 0.2s;
    }
    .button:hover {
      background-color: #1d4ed8;
    }
    .link {
      color: #666;
      font-size: 14px;
      word-break: break-all;
    }
    .footer {
      margin-top: 32px;
      padding-top: 16px;
      border-top: 1px solid #e5e7eb;
      font-size: 14px;
      color: #666;
    }
    @media (max-width: 600px) {
      body {
        padding: 10px;
      }
      .container {
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="logo">
      <h1 style="color: #2563eb; margin: 0;">UWVault</h1>
    </div>
    
    <h2 style="margin-bottom: 16px;">Reset Your Password</h2>
    
    <p>Hello,</p>
    
    <p>We received a request to reset your password for your UWVault account. Click the button below to reset your password:</p>
    
    <p style="text-align: center;">
      <a href="{{ .ConfirmationURL }}" class="button">
        Reset Password
      </a>
    </p>
    
    <p style="color: #666; font-size: 14px;">If the button doesn't work, you can copy and paste this link into your browser:</p>
    <p class="link">
      {{ .ConfirmationURL }}
    </p>
    
    <div class="footer">
      <p style="margin: 8px 0;">This password reset link will expire in 24 hours.</p>
      <p style="margin: 8px 0;">If you didn't request a password reset, please ignore this email or contact support if you have concerns.</p>
      <p style="margin: 8px 0;">
        Best regards,<br>
        The UWVault Team
      </p>
    </div>
  </div>
</body>
</html>
```


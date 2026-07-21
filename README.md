# TOTPPowerShellModule

Module for TOTP Client for PowerShell

I created a module for easier use. I did not create the OTP code.

Source: https://gist.github.com/jonfriesen/234c7471c3e3199f97d5

# How to use

```posh
# Install module from PowerShell Gallery
> Install-Module -Name TOTP

# If needed, use -Scope CurrentUser to install for current user rather than system
> Install-Module -Name TOTP -Scope CurrentUser

# otp is alias for Get-OTP

# Generate OTP code with 30 seconds window, 6 digit length:
> otp secretkeystring
856181

# Generate OTP code with 20 seconds window, 8 digit length:
> otp secretkeystring -TokenWindow 20 -TokenLength 8
72406208

# With all parameters specified, not using alias
> Get-Otp -TokenSecret 'secretkeystring' -TokenWindow 22 -TokenLength 5
18017

# Get remaining seconds in current TOTP window, default 30 second window
> Get-OTPRemainingSeconds
12

# Get remaining seconds in current TOTP window, custom 20 second window
> Get-OTPRemainingSecondsLeft -TokenWindow 20
5
```

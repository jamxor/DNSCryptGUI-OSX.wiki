# Issues with the helper

Most issues with the helper are caused by the helper not being allowed to run in the background. Without the helper, DNSCryptGUI can't communicate with the operating system.

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/settings_tab_approval.png?raw=true)

Other issues may due to the **Privacy & Security** settings on your machine. Navigate to **System Settings** -> **Privacy & Security** -> **Security** -> **Allow applications from**, and ensure its set to **App Store & Known Developers**

# Proxy Service Error

You'll see this error if DNSCryptGUI detects that the dnscrypt-proxy service is not running. The reason for this is normally due to an error within config (typo, etc).

# No logs

If DNSCrpytGUI is not producing any logs, the main reasons for this are:

     * The log files don't exist
     * The permissions on the log files are wrong

# Connection Error

If the connection status show a "Proxy is not running" error, this indicate that the system is still using the default DNS server and not going through dnscrypt-proxy. Try clicking the **Route DNS -> Proxy** button again from the main dashboard.

# DNS failure

If you're connected successfully and all the statuses are green but not able to resolve any queries, if using IPv4, ensure you've not accidentally selected an IPv6 resolver.
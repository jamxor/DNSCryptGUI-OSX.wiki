# Initial Run

Once the app has been downloaded and run, you will need to initialise the "Helper" and you will be prompted to approve it within the macOS "**General**" -> "**Login items & Extensions**" page.

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/approval_banner.png?raw=true)

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/app_approval_macos.png?raw=true)

# After Approval

After the "Helper" has been approved, the orange banner within the app will disappear and you can then go to clicking the **Start** button on the main dashboard screen, followed by the **Route DNS -> Proxy** to push all your DNS traffic via dnscrypt-proxy.

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/dashboard_tab.png?raw=true)

After this, all of the icons should go green, the **Proxy Service** state should display **Running** and the **Connection** state should display **DNS is routed through dnscrypt-proxy**

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/dashboard_tab_running.png?raw=true)

# Logging

The app has the ability to display and log output from the dnscrypt-proxy service, DNS queries from the local machine, and also NXDOMAIN queries for requests that cannot be resolved. For these to work correctly, the required log files **must** be created by the user.

For Server logs: `/opt/homebrew/var/log/dnscrypt-proxy.log` must exist
For DNS queries: `/opt/homebrew/var/log/query.log` must exist
For NXDOMAIN: `/opt/homebrew/var/log/ns.log` must exist

Each of the log files needs to be readable and writable by at least the local user account (-rw-r--r--)

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/logs_tab.png?raw=true)

# Resolvers

You can use the resolvers screen to manually select the resolver you want. The filters are the top can help you choose by protocol and there is also a search function if you know the name of your favorite resolver. Once you've chosen your resolver, click on the **Apply selection** to save the changes.

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/resolvers_tab.png?raw=true)

If you want dnscrypt-proxy to choose the resolvers automatically again, click the **Auto-select** option and again, click **Apply selection**. The default option is Auto-select. 

NOTE: The list of resolvers is automatically loaded by the app, which pulls them from `https://download.dnscrypt.info/resolvers-list/v3/`. The app then caches them onto the local disk to reduce load times and responsiveness within the UI. You can manually refresh the list by clicking the refresh arrow in the top right of the resolvers screen.

# Config

The config screen is just a basic text editor within the app which loads the dnscrypt-proxy.toml file from `/opt/homebrew/etc/dnscrypt-proxy.toml`. You can make changes within this screen to the config itself. Remember to click the **Save & restart** button to apply any changes to the config you make.

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/config_tab.png?raw=true)

If you accidentally break something within the config, you can select the **Revert** button to restore the original configuration file.

# Settings

The settings screen allows you to control additional features that the app has to offer. These features include:

     * Reinstalling the privileged helper in the event of issues
     * Setting the DNSCryptGUI app to launch on login
     * Monitor the status of the connection between your system, the dnscrypt-proxy service and the outside world
     * Install and Update dnscrypt-proxy (via homebrew)
     * Route the DNS via the proxy (IPv4 + IPv6)
     * Revert DNS back to default (IPv4 + IPv6)
     * Enable and Disable resolver filters
     * Display the log and config paths that the system expects to see

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/settings_tab_approved_running.png?raw=true)

![alt](https://github.com/jamxor/DNSCryptGUI-OSX/blob/main/wiki_images/settings_tab_p2.png?raw=true)

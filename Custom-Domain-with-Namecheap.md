Once you have your website deployed, you can point a custom domain to [your-project-id].appspot.com. It may take a couple of hours for DNS changes to propagate, so don't wait until the last minute to do this!

1. Get a free Namecheap domain at https://nc.me/.
2. Go to https://console.cloud.google.com/appengine/settings/domains. If you have multiple projects, make sure the correct project is selected.
3. Click "Add a custom domain".

    [[images/namecheap_3.png]]

4. Select "Verify a new domain...", type in your Namecheap domain, and click "Verify".

    [[images/namecheap_4.png]]

5. Copy the given TXT record in Webmaster Central.

    [[images/namecheap_9.png]]

6. In your [Namecheap Dashboard](https://ap.www.namecheap.com/), click on "Manage".

    [[images/namecheap_6.png]]

7. Select the Advanced DNS tab.

    [[images/namecheap_7.png]]

8. Create a TXT record with the copied record from step 5.

    [[images/namecheap_8.png]]

9. In Webmaster Central, click "Verify".

    [[images/namecheap_9.png]]

10. Save the default mappings in step 2.

    [[images/namecheap_10.png]]

11. Under the Advanced DNS tab in Namecheap, add the resource records given in step 3.

    [[images/namecheap_11a.png]]

    The final list of records should look something like the following, except with different IP addresses:

    [[images/namecheap_11b.png]]
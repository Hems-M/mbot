<a id="save-a-log"></a>
## Save a log for course staff

When you ask for help, send the full system log. In a terminal on the robot:

```bash
sudo journalctl -b > ~/out.txt
```

Then download `out.txt` to your laptop: in VS Code, right click the file in the file list and choose **Download**.

## Still stuck?

Email [{{ site.help_email }}](mailto:{{ site.help_email }}) with your robot name, what you tried, and the log file. You can also [report a problem on GitHub]({{ site.issues_url }}).

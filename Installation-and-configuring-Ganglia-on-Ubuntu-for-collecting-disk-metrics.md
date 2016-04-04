# Introduction

   To predict the actual workload we want to use the localhost resource monitoring data. In our case we will use Ganglia. Ganglia is a scalable distributed monitoring system. It scales well with very large numbers of servers and is useful for viewing performance metrics in near real-time.

   On the back end, Ganglia is made up of the following components:

* Gmond (Ganglia monitoring daemon): a small service that collects information about a node. This is installed on every server you want monitored.
* Gmetad (Ganglia meta daemon): a daemon on the master node that collects data from all the Gmond daemons (and other Gmetad daemons, if applicable).
* RRD (Round Robin Database) tool: a tool on the master node used to store data and visualizations for Ganglia in time series.
* PHP web front-end: a web interface on the master node that displays graphs and metrics from data in the RRD tool.

# Installation the Ganglia 

   Good Ganglia installation instructions are given in the [article](https://www.digitalocean.com/community/tutorials/introduction-to-ganglia-on-ubuntu-14-04)

# Importing gmond Python modules

   One of the modules that we wanted to use was _diskstat_ which provides I/O wait time metrics which we couldn’t find in the built in modules.

The first thing we needed to do was enable the Python module which comes built in with ganglia:

/etc/ganglia/gmond.conf

```conf
modules {
  module {
    name = "core_metrics"
  }
  ...
  module {
    name = "python_module"
    path = "/usr/lib/ganglia/modpython.so"
    params = "/usr/lib/ganglia/python_modules/"
  }
}
```

As part of this we had to point the module at the folder location where we’d be putting the python modules – the ‘params’ argument. In this case we put [diskstat.py](https://github.com/ganglia/monitor-core/blob/master/gmond/python_modules/disk/diskstat.py) into that folder.

We also needed to add the [diskstat.pyconf](https://github.com/ganglia/monitor-core/blob/master/gmond/python_modules/conf.d/diskstat.pyconf) configuration file so that ganglia knows which metrics to measure. We want to get the data on the disk IO time therefore change the file /etc/ganglia/conf.d/diskstat.pyconf so:

```conf
modules {
  module {
    name = 'diskstat'
    language = 'python'
 
    param devices {
      value = 'sda1' # Set the device for monitoring here!
    }
  }
}
 
collection_group {
  collect_every = 30
  time_threshold = 30
 
  metric {
    name = "diskstat_sda1_io_time" # Metric name in dependency of the device name
  }
  ...
}
```

The last step was to edit gmond.conf again to pick up the python configuration files:

/etc/ganglia/gmond.conf

`include ('/etc/ganglia/conf.d/*.pyconf')`

# Modifying the web-interface

This part is mainly related to Ganglia Web, not Ganglia Core. Thus, you need to install Ganglia Web on a node on which a web server is running. 

You need to make a json file diskstat_sda1_io_time_report.json under /usr/share/ganglia-webfrontend/graph.d/ as shown below:

```javascript
{
   "report_name" : "diskstat_sda1_io_time_report",
   "title" : "Diskstat SDA1 IO time",
   "vertical_label" : "ms",
   "series" : [
      { 
         "metric": "diskstat_sda1_io_time", "color": "33cc33", "label": "Elapsed time", "line_width": "2", "type": "stack" 
      }
   ]
}
```

Next you need to restart Ganglia-monitor, Gmetad and Apache:

`sudo service ganglia-monitor restart && sudo service gmetad restart && sudo service apache2 restart`
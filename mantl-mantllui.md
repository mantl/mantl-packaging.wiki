- mantllui: **mantl-mantllui**
  Mantlui consolidates the web UIs of various components in Mantl, including Mesos, Marathon, Chronos, and Consul at a single url on port 80 (http) or 443 (https).
  - Dependencies
      - src: mesos/controllers.js
        dest: /usr/share/mesos/webui/master/static/js
      - src: mesos/services.js
        dest: /usr/share/mesos/webui/master/static/js
      - src: mesos/app.js
        dest: /usr/share/mesos/webui/master/static/js
      - src: mesos/index.html
        dest: /usr/share/mesos/webui/master/static
      - src: mesos/pailer.html
        dest: /usr/share/mesos/webui/master/static

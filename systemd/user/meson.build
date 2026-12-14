if not get_option('simple-slices').allowed()
  install_data(
    'app-graphical.slice',
    install_dir: SD_USER_DIR,
    install_mode: 'rw-r--r--',
  )
  install_data(
    'background-graphical.slice',
    install_dir: SD_USER_DIR,
    install_mode: 'rw-r--r--',
  )
  install_data(
    'session-graphical.slice',
    install_dir: SD_USER_DIR,
    install_mode: 'rw-r--r--',
  )
endif
install_data(
  'app-_defaults_50-uwsm.conf',
  install_dir: join_paths(SD_USER_DIR, 'app-.scope.d'),
  rename: '50-uwsm.conf',
  install_mode: 'rw-r--r--',
)
install_data(
  'app-_defaults_50-uwsm.conf',
  install_dir: join_paths(SD_USER_DIR, 'app-.service.d'),
  rename: '50-uwsm.conf',
  install_mode: 'rw-r--r--',
)
install_data(
  'wayland-session-envelope@.target',
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
install_data(
  'wayland-session-pre@.target',
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
install_data(
  'wayland-session-shutdown.target',
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
install_data(
  'wayland-session@.target',
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
install_data(
  'wayland-session-xdg-autostart@.target',
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
configure_file(
  input: 'wayland-session-bindpid@.service.in',
  output: 'wayland-session-bindpid@.service',
  configuration: conf,
  install: true,
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
configure_file(
  input: 'wayland-session-waitenv.service.in',
  output: 'wayland-session-waitenv.service',
  configuration: conf,
  install: true,
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
configure_file(
  input: 'wayland-wm-app-daemon.service.in',
  output: 'wayland-wm-app-daemon.service',
  configuration: conf,
  install: true,
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
configure_file(
  input: 'wayland-wm-env@.service.in',
  output: 'wayland-wm-env@.service',
  configuration: conf,
  install: true,
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
configure_file(
  input: 'wayland-wm@.service.in',
  output: 'wayland-wm@.service',
  configuration: conf,
  install: true,
  install_dir: SD_USER_DIR,
  install_mode: 'rw-r--r--',
)
if get_option('fumon').allowed()
  configure_file(
    input: 'fumon.service.in',
    output: 'fumon.service',
    configuration: conf,
    install: true,
    install_dir: SD_USER_DIR,
    install_mode: 'rw-r--r--',
  )
endif
if get_option('ttyautolock').allowed()
  configure_file(
    input: 'ttyautolock@.service.in',
    output: 'ttyautolock@.service',
    configuration: conf,
    install: true,
    install_dir: SD_USER_DIR,
    install_mode: 'rw-r--r--',
  )
endif

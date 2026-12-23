scdoc = dependency('scdoc', version: '>=1.9.2', native: true, required: get_option('man-pages'))
if scdoc.found()
  scdoc_prog = find_program(scdoc.get_variable(pkgconfig: 'scdoc'), native: true)
  mandir = get_option('mandir')
  man_files = [
    'uwsm.1.scd',
    'uwsm-app.1.scd',
    'uwsm-plugins.3.scd',
  ]

  if get_option('fumon').allowed()
    man_files = man_files + ['fumon.1.scd']
  endif
  if get_option('uuctl').allowed()
    man_files = man_files + ['uuctl.1.scd']
  endif
  if get_option('ttyautolock').allowed()
    man_files = man_files + ['ttyautolock.1.scd']
  endif

  # dedicated configuration for templated manpages, so that the shared
  # configuration object is not modified after being used
  man_conf = configuration_data()
  man_conf.set('GSLICESUFFIX', conf.get('GSLICESUFFIX'))

  # default slice selector, unset in simple slices mode
  if get_option('simple-slices').allowed()
    man_conf.set('G_SLICE_DEFAULT', '*unset*')
    man_conf.set('DEFAULT_NODE', ' (default behavior)')
    man_conf.set('DEFAULT_DE', ' (Can be preset with *UWSM_INSERT_XSD=true*)')
  else
    man_conf.set('G_SLICE_DEFAULT', '*a*')
    man_conf.set('DEFAULT_NODE', ' (Can be preset with *UWSM_INSERT_XSD=false*)')
    man_conf.set('DEFAULT_DE', ' (default behavior)')
  endif

  # deprecated nested slices, mentioned only while they are still shipped
  if not get_option('simple-slices').allowed()
    man_conf.set('G_PARAGRAPH', '''

*uwsm* provides custom nested slices for apps to live in and be terminated on
session end (this feature is being deprecated and will be removed in future
versions):
- *app-graphical.slice*
- *background-graphical.slice*
- *session-graphical.slice*''')
  else
    man_conf.set('G_PARAGRAPH', '')
  endif

  # these two are generated from templates, configure_file() returns their
  # build dir locations to be passed to custom_target() by reference
  generated_man_files = {
    'uwsm.1.scd': configure_file(
      input: 'uwsm.1.scd.in',
      output: 'uwsm.1.scd',
      configuration: man_conf,
    ),
    'uwsm-app.1.scd': configure_file(
      input: 'uwsm-app.1.scd.in',
      output: 'uwsm-app.1.scd',
      configuration: man_conf,
    ),
  }

  foreach filename : man_files
    topic = filename.split('.')[-3].split('/')[-1]
    section = filename.split('.')[-2]
    output = '@0@.@1@'.format(topic, section)

    custom_target(
      output,
      input: generated_man_files.has_key(filename)
        ? generated_man_files[filename]
        : filename,
      output: output,
      command: scdoc_prog,
      install: true,
      feed: true,
      capture: true,
      install_dir: '@0@/man@1@'.format(mandir, section)
    )
  endforeach
endif

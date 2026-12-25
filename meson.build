project('singularity-colorpicker',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
subdir('po')

if get_option('legacy_vala')
  add_languages('vala', 'c')
  add_project_arguments('-DGETTEXT_PACKAGE="singularity-colorpicker"', language: 'c')
  gtk_dep  = dependency('sit-1')
  gee_dep  = dependency('gee-0.8')
  json_dep = dependency('json-glib-1.0')
  gio_dep  = dependency('gio-2.0')
  math_dep = meson.get_compiler('c').find_library('m')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  core = files('legacy/src/color.vala', 'legacy/src/named.vala', 'legacy/src/portal.vala', 'legacy/src/vision.vala',
    'legacy/src/extract.vala', 'legacy/src/export.vala', 'legacy/src/fix.vala')

  executable('singularity-colorpicker',
    core + files('legacy/src/wheel.vala', 'legacy/src/image.vala', 'legacy/src/window.vala', 'legacy/src/search.vala',
      'legacy/src/colors_bus.vala', 'legacy/src/agent_intents.vala', 'legacy/src/app.vala'),
    dependencies: [gtk_dep, gee_dep, json_dep, gio_dep, math_dep, libsingularity_dep],
    install: true
  )

  foreach name : ['color', 'features']
    test(name, executable('colorpicker-' + name + '-test',
      core + files('legacy/tests' / name + '_test.vala'),
      dependencies: [gee_dep, json_dep, gio_dep, math_dep],
    ))
  endforeach
elif get_option('foundation_binary') == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-colorpicker', check: true)
  custom_target('singularity-colorpicker',
    output: 'singularity-colorpicker',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-colorpicker',
              '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(get_option('foundation_binary'),
    rename: 'singularity-colorpicker',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_data('data/capabilities/dev.sinty.ColorPicker1.ini', 'data/capabilities/dev.sinty.Collab.Color1.ini',
  install_dir: get_option('datadir') / 'singularity' / 'capabilities'
)

install_data('data/dev.sinty.colorpicker.search.ini',
  rename: 'dev.sinty.colorpicker.ini',
  install_dir: get_option('datadir') / 'singularity' / 'search-providers'
)

service_conf = configuration_data()
service_conf.set('bindir', get_option('prefix') / get_option('bindir'))
configure_file(
  input: 'data/dev.sinty.colorpicker.service.in',
  output: 'dev.sinty.colorpicker.service',
  configuration: service_conf,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.colorpicker.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.colorpicker.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.colorpicker.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.colorpicker.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.colorpicker.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)

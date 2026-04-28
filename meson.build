project('example-app', ['c', 'vala'],
  version : '0.0.1')

hello_deps = [
    dependency('glib-2.0'),
    dependency('gobject-2.0'),
]

example_app_deps = [
    dependency('gtk4', version : '>=4.12'),
]

hello_exe = executable('hello', 'src/hello.vala', dependencies : hello_deps, install : true)
example_app_exe = executable('ExampleApp', 'src/ExampleApp.vala', dependencies : example_app_deps, install : true)
minimal_app_exe = executable('MinimalApp', 'src/MinimalApp.vala', dependencies : example_app_deps, install : true)
basic_app_exe = executable('BasicApp', 'src/BasicApp.vala', dependencies : example_app_deps, install : true)
text_file_viewer_exe = executable('TextFileViewer', 'src/TextFileViewer.vala', dependencies : example_app_deps, install : true)
list_view_exe = executable('ListView', 'src/ListView.vala', dependencies : example_app_deps, install : true)
list_view_check_buttons_exe = executable('ListViewCheckButtons', 'src/ListViewCheckButtons.vala', dependencies : example_app_deps, install : true)
column_view_exe = executable('ColumnView', 'src/ColumnView.vala', dependencies : example_app_deps, install : true)
clipboard_exe = executable('Clipboard', 'src/Clipboard.vala', dependencies : example_app_deps, install : true)
entry_completion_two_cells_exe = executable('EntryCompletionTwoCells', 'src/EntryCompletionTwoCells.vala', dependencies : example_app_deps, install : true)

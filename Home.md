# Otf2Filter 

## Developers Corner
### IoFileFilter
Implemented definition callbacks:
* `global_string_callback`: `const char *, OTF2_StringRef -> map<OTF2_StringRef, std::string>`
* `global_io_regular_file_callback`: `OTF2_StringRef, OTF2_IoFileRef -> set<OTF2_IoFileRef>`
* `global_io_file_property_callback`: `OTF2_IoFileRef`
* `global_io_handle_callback`: `OTF2_IoFileRef, OTF2_IoHandleRef -> set<OTF2_IoHandleRef>`, check here parent!
* `local_string_callback`: `const char *, OTF2_StringRef`
* `local_io_regular_file_callback`: `OTF2_StringRef, OTF2_IoFileRef`
* `local_io_file_property_callback`: `OTF2_IoFileRef`
* `local_io_handle_callback`: `OTF2_IoFileRef, OTF2_IoHandleRef`

Implemented event callbacks:
* `event_io_create_handle_callback`: `OTF2_IoHandleRef`
* `event_io_destroy_handle_callback`: `OTF2_IoHandleRef`
* `event_io_duplicate_handle_callback`: `OTF2_IoHandleRef`
* `event_io_seek_callback`: `OTF2_IoHandleRef`
* `event_io_change_status_flags_callback`: `OTF2_IoHandleRef`
* `event_io_delete_file_callback`: `OTF2_IoFileRef`
* `event_io_operation_begin_callback`: `OTF2_IoHandleRef`
* `event_io_operation_test_callback`: `OTF2_IoHandleRef`
* `event_io_operation_issued_callback`: `OTF2_IoHandleRef`
* `event_io_operation_complete_callback`: `OTF2_IoHandleRef`
* `event_io_operation_cancelled_callback`: `OTF2_IoHandleRef`
* `event_io_acquire_lock_callback`: `OTF2_IoHandleRef`
* `event_io_release_lock_callback`: `OTF2_IoHandleRef`
* `event_io_try_lock_callback`: `OTF2_IoHandleRef`
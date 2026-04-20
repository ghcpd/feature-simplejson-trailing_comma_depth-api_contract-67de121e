# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest simplejson/tests/test_decode.py::TestDecode::test_array_hook simplejson/tests/test_decode.py::TestDecode::test_array_hook_empty simplejson/tests/test_decode.py::TestDecode::test_array_hook_nested_in_object simplejson/tests/test_decode.py::TestDecode::test_array_hook_with_object_hook -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.

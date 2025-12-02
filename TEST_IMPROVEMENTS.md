# Test Improvements and New Test Recommendations

## Executive Summary

The codebase currently has **minimal test coverage** with only 1 integration test in `tests/integration/test_attesation.py`. This document outlines comprehensive recommendations for new test scripts and test functions to improve code quality and reliability.

---

## 1. New Test Scripts to Create

### 1.1 Unit Tests for Core Chute Functionality

#### `tests/unit/test_chute_base.py`
**Purpose**: Test the core `Chute` class functionality

**Recommended test functions**:
- `test_chute_initialization()` - Test Chute object creation with various parameters
- `test_chute_uid_generation()` - Verify UUID generation is consistent for same username/name
- `test_chute_properties()` - Test all property getters (name, readme, tagline, uid, etc.)
- `test_startup_hook_registration()` - Test `on_startup()` decorator registration
- `test_shutdown_hook_registration()` - Test `on_shutdown()` decorator registration
- `test_startup_hook_priority_ordering()` - Verify hooks execute in correct priority order
- `test_shutdown_hook_priority_ordering()` - Verify shutdown hooks respect priority
- `test_async_startup_hooks()` - Test async startup hook execution
- `test_sync_startup_hooks()` - Test synchronous startup hook execution
- `test_cord_registration()` - Test that cords are properly added to the chute
- `test_job_registration()` - Test that jobs are properly added to the chute
- `test_no_proxy_environment_setup()` - Test NO_PROXY environment variable configuration

#### `tests/unit/test_cord.py`
**Purpose**: Test Cord (API endpoint) functionality

**Recommended test functions**:
- `test_cord_initialization()` - Test Cord creation with various parameters
- `test_path_validation()` - Test path validation regex and normalization
- `test_invalid_path_rejection()` - Test that invalid paths raise `InvalidPath` exception
- `test_duplicate_path_detection()` - Test that duplicate paths raise `DuplicatePath` exception
- `test_passthrough_path_validation()` - Test passthrough path validation
- `test_public_api_path_validation()` - Test public API path validation
- `test_schema_extraction()` - Test input/output schema extraction
- `test_minimal_schema_generation()` - Test minimal input schema generation
- `test_decorator_application()` - Test that `@cord` decorator works correctly
- `test_stream_mode_configuration()` - Test streaming response configuration
- `test_passthrough_mode_configuration()` - Test passthrough mode setup

#### `tests/unit/test_job.py`
**Purpose**: Test Job functionality

**Recommended test functions**:
- `test_job_initialization()` - Test Job creation with various parameters
- `test_port_validation()` - Test Port model validation (valid ranges, protocols)
- `test_invalid_port_rejection()` - Test that invalid ports raise ValueError
- `test_duplicate_port_detection()` - Test duplicate port detection
- `test_timeout_validation()` - Test timeout value validation (None or 30s-24h)
- `test_ssh_port_injection()` - Test that SSH port is automatically added when ssh=True
- `test_job_decorator_application()` - Test that `@job` decorator works correctly
- `test_upload_flag_configuration()` - Test upload configuration

### 1.2 Unit Tests for Configuration

#### `tests/unit/test_config.py`
**Purpose**: Test configuration loading and validation

**Recommended test functions**:
- `test_config_loading_from_file()` - Test loading config from standard path
- `test_config_loading_from_env_path()` - Test loading from CHUTES_CONFIG_PATH
- `test_missing_config_handling()` - Test behavior when config file is missing
- `test_allow_missing_flag()` - Test CHUTES_ALLOW_MISSING environment variable
- `test_auth_config_parsing()` - Test AuthConfig dataclass population
- `test_generic_config_parsing()` - Test GenericConfig dataclass population
- `test_missing_auth_section_handling()` - Test error when [auth] section missing
- `test_api_base_url_fallback()` - Test fallback to CHUTES_API_URL env var
- `test_config_caching()` - Test that config is cached after first load
- `test_get_generic_config_caching()` - Test lru_cache on get_generic_config()

### 1.3 Unit Tests for Authentication

#### `tests/unit/test_auth.py`
**Purpose**: Test authentication and request signing

**Recommended test functions**:
- `test_get_signing_message_with_payload()` - Test signing message generation with payload
- `test_get_signing_message_with_purpose()` - Test signing message generation with purpose
- `test_get_signing_message_with_hash()` - Test signing message with payload hash
- `test_get_signing_message_missing_params()` - Test error when neither payload nor purpose provided
- `test_sign_request_with_dict_payload()` - Test request signing with dict payload
- `test_sign_request_with_string_payload()` - Test request signing with string payload
- `test_sign_request_with_purpose()` - Test request signing with purpose only
- `test_signature_headers_generation()` - Test that all required headers are generated
- `test_nonce_generation()` - Test nonce is current timestamp
- `test_keypair_signature()` - Test cryptographic signature generation
- `test_content_type_header()` - Test Content-Type header for JSON payloads

### 1.4 Unit Tests for Image Directives

#### `tests/unit/test_image_directives.py`
**Purpose**: Test Docker image directive validation

**Recommended test functions**:
- `test_from_directive_valid_image()` - Test FROM directive with valid image names
- `test_from_directive_with_tag()` - Test image with tag (e.g., ubuntu:20.04)
- `test_from_directive_with_digest()` - Test image with SHA256 digest
- `test_from_directive_with_registry()` - Test image with registry prefix
- `test_from_directive_invalid_image()` - Test rejection of invalid image names
- `test_image_regex_validation()` - Test IMAGE_RE regex pattern matching

### 1.5 Integration Tests for API Endpoints

#### `tests/integration/test_crud_operations.py`
**Purpose**: Test CRUD operations for chutes, images, API keys, secrets

**Recommended test functions**:
- `test_list_chutes()` - Test listing chutes with pagination
- `test_list_chutes_with_filter()` - Test filtering chutes by name
- `test_get_chute_by_id()` - Test retrieving a specific chute
- `test_get_chute_by_name()` - Test retrieving a chute by name
- `test_delete_chute()` - Test chute deletion
- `test_list_images()` - Test listing images
- `test_get_image()` - Test retrieving a specific image
- `test_delete_image()` - Test image deletion
- `test_list_api_keys()` - Test listing API keys
- `test_get_api_key()` - Test retrieving API key
- `test_delete_api_key()` - Test API key deletion
- `test_list_secrets()` - Test listing secrets
- `test_get_secret()` - Test retrieving secret
- `test_delete_secret()` - Test secret deletion
- `test_pagination()` - Test pagination across all object types
- `test_include_public_flag()` - Test include_public parameter

#### `tests/integration/test_cord_execution.py`
**Purpose**: Test actual Cord/endpoint execution

**Recommended test functions**:
- `test_cord_remote_call()` - Test remote cord execution
- `test_cord_stream_call()` - Test streaming cord execution
- `test_cord_passthrough_call()` - Test passthrough mode
- `test_cord_with_pydantic_validation()` - Test input validation with Pydantic models
- `test_cord_error_handling()` - Test error responses from cords
- `test_cord_encryption()` - Test encrypted response handling
- `test_cord_pickle_deserialization()` - Test args/kwargs deserialization
- `test_cord_unsafe_pickle_rejection()` - Test fickling safety checks
- `test_cord_metrics_recording()` - Test that metrics are properly recorded

#### `tests/integration/test_job_execution.py`
**Purpose**: Test Job execution and lifecycle

**Recommended test functions**:
- `test_job_successful_execution()` - Test job runs to completion
- `test_job_with_output_files()` - Test job output file upload
- `test_job_timeout_handling()` - Test job timeout after configured duration
- `test_job_cancellation()` - Test job cancellation via cancel_event
- `test_job_error_handling()` - Test job failure and error reporting
- `test_job_status_updates()` - Test status updates to external endpoint
- `test_job_log_file_upload()` - Test that log files are uploaded
- `test_job_metrics_recording()` - Test job metrics (duration, status)
- `test_job_with_ports()` - Test job with exposed ports
- `test_job_ssh_port_exposure()` - Test SSH port configuration

### 1.6 Integration Tests for GPU Verification

#### `tests/integration/test_gpu_verification.py`
**Purpose**: Expand GPU verification testing beyond just nonce

**Recommended test functions**:
- `test_get_nonce()` - ✅ Already exists in test_attesation.py
- `test_graval_verifier_initialization()` - Test GravalGpuVerifier creation
- `test_tee_verifier_initialization()` - Test TeeGpuVerifier creation
- `test_verifier_factory_pattern()` - Test GpuVerifier.create() factory method
- `test_graval_gather_gpus()` - Test GPU enumeration for Graval
- `test_graval_proof_generation()` - Test Graval proof generation (mocked)
- `test_graval_symmetric_key_decryption()` - Test symmetric key extraction
- `test_graval_challenge_response()` - Test challenge-response flow
- `test_tee_attestation_session()` - Test TLS session configuration
- `test_tee_get_gpu_evidence()` - Test GPU attestation evidence retrieval
- `test_tee_gather_gpus()` - Test GPU enumeration for TEE
- `test_tee_verify_devices()` - Test full TEE verification flow

### 1.7 Unit Tests for Utilities

#### `tests/unit/test_schema_extractor.py`
**Purpose**: Test schema extraction from function signatures

**Recommended test functions**:
- `test_extract_models_from_function()` - Test model extraction from function signature
- `test_extract_schemas_from_function()` - Test schema extraction
- `test_get_minimal_schema()` - Test minimal schema generation
- `test_extract_from_pydantic_model()` - Test extraction from Pydantic models
- `test_extract_from_typed_dict()` - Test extraction from TypedDict
- `test_extract_from_dataclass()` - Test extraction from dataclasses

#### `tests/unit/test_node_selector.py`
**Purpose**: Test NodeSelector functionality

**Recommended test functions**:
- `test_node_selector_initialization()` - Test NodeSelector creation
- `test_node_selector_validation()` - Test node selector constraint validation
- `test_node_selector_serialization()` - Test serialization for API

### 1.8 Unit Tests for Exception Handling

#### `tests/unit/test_exceptions.py`
**Purpose**: Test custom exception classes

**Recommended test functions**:
- `test_invalid_path_exception()` - Test InvalidPath exception
- `test_duplicate_path_exception()` - Test DuplicatePath exception
- `test_still_provisioning_exception()` - Test StillProvisioning exception
- `test_authentication_required_exception()` - Test AuthenticationRequired exception
- `test_not_configured_exception()` - Test NotConfigured exception

### 1.9 Integration Tests for Metrics

#### `tests/integration/test_metrics.py`
**Purpose**: Test Prometheus metrics collection

**Recommended test functions**:
- `test_last_request_timestamp_metric()` - Test timestamp metric updates
- `test_total_requests_counter()` - Test request counter increments
- `test_request_duration_histogram()` - Test duration histogram observations
- `test_metrics_labels()` - Test that metrics have correct labels (chute_id, function, status)
- `test_metrics_for_successful_requests()` - Test metrics for 200 responses
- `test_metrics_for_failed_requests()` - Test metrics for 500 errors
- `test_metrics_for_jobs()` - Test job-specific metrics (status 700/750)

### 1.10 Unit Tests for Context Detection

#### `tests/unit/test_context.py`
**Purpose**: Test local/remote context detection

**Recommended test functions**:
- `test_is_local_detection()` - Test local environment detection
- `test_is_remote_detection()` - Test remote environment detection
- `test_context_with_env_override()` - Test CHUTES_EXECUTION_CONTEXT override

---

## 2. Additional Test Functions for Existing Tests

### 2.1 Expand `tests/integration/test_attesation.py`

Current state: Only has `test_get_nonce()`

**Add these functions**:
- `test_tee_verifier_full_flow()` - Test complete verification flow
- `test_nonce_format_validation()` - Test nonce is hexadecimal string
- `test_nonce_uniqueness()` - Test multiple nonce requests return different values
- `test_get_nonce_with_different_urls()` - Test nonce retrieval from various base URLs
- `test_attestation_session_ssl_configuration()` - Test SSL context is properly configured
- `test_gather_gpus_response_parsing()` - Test GPU list parsing from attestation service

---

## 3. Test Infrastructure Improvements

### 3.1 Create Test Fixtures (`tests/conftest.py`)

Currently empty. Should contain:

```python
# Mock configurations
@pytest.fixture
def mock_config():
    """Provide mock configuration for tests"""

@pytest.fixture
def mock_auth_config():
    """Provide mock authentication configuration"""

# Mock Chute instances
@pytest.fixture
def sample_chute():
    """Create a sample Chute instance for testing"""

# Mock HTTP sessions
@pytest.fixture
def mock_aiohttp_session():
    """Mock aiohttp session for HTTP tests"""

# Temporary directories
@pytest.fixture
def temp_config_dir():
    """Create temporary config directory"""

# Environment variable mocking
@pytest.fixture
def mock_env():
    """Mock environment variables"""
```

### 3.2 Create Test Utilities (`tests/utils.py`)

**Create new file with**:
- `create_test_chute()` - Helper to create test Chute instances
- `create_test_cord()` - Helper to create test Cord instances
- `create_test_job()` - Helper to create test Job instances
- `mock_api_response()` - Helper to mock API responses
- `assert_valid_uuid()` - Helper to validate UUID format
- `assert_valid_headers()` - Helper to validate request headers

### 3.3 Create pytest Configuration (`pytest.ini`)

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
asyncio_mode = auto
markers =
    unit: Unit tests
    integration: Integration tests
    slow: Slow-running tests
    gpu: Tests requiring GPU
    network: Tests requiring network access
```

### 3.4 Create Test Requirements (`requirements-test.txt`)

```txt
pytest>=7.4.0
pytest-asyncio>=0.21.0
pytest-cov>=4.1.0
pytest-mock>=3.11.1
pytest-timeout>=2.1.0
httpx>=0.24.1
respx>=0.20.2
freezegun>=1.2.2
faker>=19.2.0
```

---

## 4. Test Coverage Goals

### 4.1 Priority 1 (Critical - Implement First)

1. **Core Chute functionality** (`test_chute_base.py`)
   - Covers the main application class
   - Essential for ensuring basic functionality works

2. **Configuration loading** (`test_config.py`)
   - Critical for application startup
   - Prevents configuration-related failures

3. **Authentication** (`test_auth.py`)
   - Security-critical functionality
   - Must ensure proper request signing

4. **Cord functionality** (`test_cord.py`)
   - Core API endpoint functionality
   - High usage in production

### 4.2 Priority 2 (Important - Implement Soon)

1. **Job execution** (`test_job.py`, `test_job_execution.py`)
   - Critical for job-based workflows
   - Complex lifecycle needs testing

2. **CRUD operations** (`test_crud_operations.py`)
   - User-facing functionality
   - Important for CLI reliability

3. **GPU verification** (expand `test_gpu_verification.py`)
   - Security and trust critical
   - Currently minimal coverage

### 4.3 Priority 3 (Nice to Have - Implement Later)

1. **Schema extraction** (`test_schema_extractor.py`)
2. **Image directives** (`test_image_directives.py`)
3. **Metrics** (`test_metrics.py`)
4. **Utilities** (`test_context.py`, `test_exceptions.py`)

---

## 5. Testing Best Practices to Follow

### 5.1 General Guidelines

- **Use descriptive test names** that explain what is being tested
- **Follow AAA pattern**: Arrange, Act, Assert
- **One assertion per test** (when practical)
- **Mock external dependencies** (network, filesystem, environment)
- **Use fixtures** for common setup/teardown
- **Test edge cases** and error conditions
- **Use parametrize** for testing multiple similar scenarios

### 5.2 Async Testing

- Use `@pytest.mark.asyncio` for async tests
- Properly await all async functions
- Mock async context managers correctly
- Test both successful and failed async operations

### 5.3 Integration Testing

- Use real configurations when possible (in test mode)
- Mock external API calls to avoid network dependencies
- Test full request/response cycles
- Verify side effects (metrics, logs, file creation)

---

## 6. Continuous Improvement

### 6.1 Code Coverage Tracking

Set up coverage reporting:
```bash
pytest --cov=chutes --cov-report=html --cov-report=term
```

**Coverage goals**:
- Overall: 80%+
- Core modules (chute/base.py, cord.py, job.py): 90%+
- Critical security modules (auth.py, verify.py): 95%+

### 6.2 Test Performance

- Mark slow tests with `@pytest.mark.slow`
- Run fast tests in CI, slow tests nightly
- Set reasonable timeouts for integration tests

### 6.3 Test Documentation

- Add docstrings to test functions explaining what they test
- Document test fixtures and their purposes
- Maintain this improvement document as tests are added

---

## 7. Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- ✅ Set up pytest infrastructure (conftest.py, pytest.ini)
- ✅ Create test utilities and fixtures
- ✅ Implement Priority 1 unit tests

### Phase 2: Core Coverage (Week 3-4)
- ✅ Implement Priority 2 tests
- ✅ Set up coverage tracking
- ✅ Reach 60% overall coverage

### Phase 3: Comprehensive Coverage (Week 5-6)
- ✅ Implement Priority 3 tests
- ✅ Add edge case tests
- ✅ Reach 80% overall coverage

### Phase 4: Maintenance (Ongoing)
- ✅ Add tests for new features
- ✅ Maintain coverage above 80%
- ✅ Regular test refactoring and improvement

---

## Summary

This document outlines **10 new test files** with **130+ new test functions** to comprehensively test the Chutes codebase. The focus is on creating new tests rather than modifying existing ones, building a robust test suite from the ground up.

**Key Numbers**:
- **Current tests**: 1 file, 1 test function
- **Recommended tests**: 10+ files, 130+ test functions
- **Coverage increase**: From ~0% to 80%+

**Next Steps**:
1. Review and prioritize test files based on critical functionality
2. Set up test infrastructure (conftest.py, pytest.ini, etc.)
3. Begin implementing Priority 1 tests
4. Track coverage and iterate

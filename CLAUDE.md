# MediaPipe Development Guide for AI Assistants

**Version:** 1.0
**Last Updated:** 2025-11-17
**Purpose:** Comprehensive guide for AI assistants working on the MediaPipe codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Architectural Concepts](#key-architectural-concepts)
4. [Development Workflows](#development-workflows)
5. [Build System](#build-system)
6. [Testing](#testing)
7. [Code Conventions](#code-conventions)
8. [Common Patterns](#common-patterns)
9. [Platform-Specific Considerations](#platform-specific-considerations)
10. [Important Files and Directories](#important-files-and-directories)
11. [Things to Avoid](#things-to-avoid)
12. [Best Practices](#best-practices)
13. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### What is MediaPipe?

MediaPipe is Google's **open-source framework for building multimodal on-device machine learning pipelines**. It enables real-time inference on mobile, web, desktop, and edge devices.

**Core Capabilities:**
- Vision tasks (face, hand, pose, object detection, segmentation)
- Audio tasks (classification, embedding)
- Text tasks (classification, embedding, language detection)
- GenAI tasks (LLM-based image generation)
- Custom ML pipeline construction

**Technology Stack:**
- Primary language: C++ (core framework)
- Bindings: Python, Java, JavaScript/TypeScript, Objective-C
- Build system: Bazel
- ML inference: TensorFlow Lite
- Data serialization: Protocol Buffers

### Repository Statistics

```
Root: /home/user/mediapipe/
- C++ files: 2,105
- Python files: 296
- JavaScript/TypeScript files: 149
- Protocol Buffers: 330
- BUILD files: 492
- Total framework files: 1,562
```

---

## Codebase Structure

### Directory Hierarchy

```
mediapipe/
├── framework/              # Core graph execution engine
│   ├── calculator_*.{h,cc}    # Calculator infrastructure
│   ├── packet.{h,cc}          # Data packet abstraction
│   ├── graph/                 # Graph execution logic
│   ├── stream_handler/        # Stream processing
│   ├── tool/                  # Framework utilities
│   └── deps/                  # Internal dependencies
│
├── calculators/            # Processing components
│   ├── core/                  # Basic operations (mux, gate, flow)
│   ├── image/                 # Image transformations
│   ├── audio/                 # Audio processing
│   ├── tensor/                # Tensor operations
│   ├── tflite/                # TensorFlow Lite inference
│   ├── tensorflow/            # TensorFlow integration
│   ├── util/                  # Utility calculators
│   ├── video/                 # Video analysis
│   └── internal/              # Google-internal calculators
│
├── tasks/                  # High-level task APIs
│   ├── cc/                    # C++ implementations
│   │   ├── vision/              # Vision tasks
│   │   ├── audio/               # Audio tasks
│   │   ├── text/                # Text tasks
│   │   ├── genai/               # GenAI tasks
│   │   └── core/                # Common task infrastructure
│   ├── python/                # Python bindings
│   ├── java/                  # Java/Android bindings
│   ├── ios/                   # iOS implementations
│   ├── web/                   # JavaScript/Web implementations
│   ├── c/                     # C API
│   └── metadata/              # Model metadata utilities
│
├── modules/                # Reusable ML subgraphs
│   ├── face_detection/
│   ├── face_landmark/
│   ├── hand_landmark/
│   ├── pose_landmark/
│   ├── holistic_landmark/
│   ├── objectron/
│   ├── palm_detection/
│   └── iris_landmark/
│
├── graphs/                 # Complete solution pipelines
│   ├── face_detection/
│   ├── face_mesh/
│   ├── hand_tracking/
│   ├── pose_tracking/
│   ├── holistic_tracking/
│   ├── object_detection/
│   └── ...19 total solutions
│
├── python/                 # Python-specific code
│   ├── solutions/             # Legacy high-level APIs
│   ├── pybind/                # C++ bindings
│   └── BUILD                  # Python build rules
│
├── java/                   # Java bindings
│   └── com/google/mediapipe/
│
├── objc/                   # Objective-C for iOS
│
├── web/                    # JavaScript/Web implementation
│   ├── graph_runner/          # Web graph executor
│   └── BUILD
│
├── gpu/                    # GPU acceleration
│   ├── gl_*.{h,cc}            # OpenGL support
│   ├── metal_*.{h,mm}         # Metal (Apple) support
│   ├── webgpu/                # WebGPU support
│   └── gpu_buffer.h           # GPU buffer abstraction
│
├── util/                   # Utilities
│   ├── annotation_renderer.{h,cc}
│   ├── audio_decoder.{h,cc}
│   ├── tracking/
│   └── filtering/
│
├── model_maker/            # Model customization tools
│   └── python/
│       ├── vision/
│       ├── text/
│       └── core/
│
├── examples/               # Reference implementations
│   ├── desktop/               # C++ examples
│   ├── android/               # Android examples
│   ├── ios/                   # iOS examples
│   └── coral/                 # Edge TPU examples
│
├── docs/                   # Documentation
│   ├── framework_concepts/
│   ├── solutions/
│   └── getting_started/
│
└── third_party/            # External dependencies
    ├── BUILD
    └── *.diff                 # Patches for dependencies
```

### Key Source Files

**Framework Core:**
- `mediapipe/framework/calculator_graph.{h,cc}` - Graph execution engine (61,308 lines)
- `mediapipe/framework/calculator_base.{h,cc}` - Base class for all calculators
- `mediapipe/framework/packet.{h,cc}` - Immutable data container (33,717 lines)
- `mediapipe/framework/calculator_context.{h,cc}` - Calculator execution context
- `mediapipe/framework/timestamp.{h,cc}` - Timestamp management
- `mediapipe/framework/port/status.h` - Error handling
- `mediapipe/framework/deps/status.h` - Status utilities

**Build Configuration:**
- `WORKSPACE` - Bazel workspace definition
- `BUILD.bazel` - Root build file
- `.bazelrc` - Bazel build configuration
- `.bazelversion` - Required Bazel version
- `setup.py` - Python package setup

**Python Entry Points:**
- `mediapipe/python/solutions/` - Legacy Python APIs
- `mediapipe/tasks/python/` - Modern Task APIs

---

## Key Architectural Concepts

### The MediaPipe Framework

MediaPipe uses a **Directed Acyclic Graph (DAG)** architecture where data flows through processing nodes.

#### Core Abstractions

**1. Packets**
```cpp
// Immutable data container with timestamp
template <typename T>
class Packet {
  // Contains data of type T
  // Has associated timestamp
  // Immutable after creation
  // Reference counted
};
```

**Usage:**
- All data flows as Packets
- Packets carry timestamps for synchronization
- Packets are immutable (thread-safe)
- Use `MakePacket<T>(data)` to create
- Use `.Get<T>()` to extract data

**2. Calculators**
```cpp
// Processing unit that transforms inputs to outputs
class CalculatorBase {
  // GetContract() - Define input/output contracts
  // Open() - Initialize calculator
  // Process() - Process input packets
  // Close() - Cleanup
};
```

**Calculator Lifecycle:**
1. **GetContract()** - Declare inputs/outputs (static)
2. **Open()** - One-time initialization
3. **Process()** - Called for each input packet set
4. **Close()** - Cleanup and finalization

**3. Graphs**
```protobuf
# Graph defined in .pbtxt format
node {
  calculator: "ImageTransformationCalculator"
  input_stream: "IMAGE:input_video"
  output_stream: "IMAGE:transformed_video"
  options: { ... }
}
```

**Key Concepts:**
- **Streams**: Named connections carrying packet sequences
- **Side Packets**: Static configuration data
- **Input Streams**: Data flowing into calculator
- **Output Streams**: Data flowing out of calculator
- **Nodes**: Calculator instances in the graph

#### Graph Execution Model

**Synchronization:**
- Timestamps ensure temporal coherence
- Input packets with same timestamp processed together
- Output packets inherit input timestamps (by default)

**Scheduling:**
- Event-driven execution
- Parallel processing where possible
- Resource pooling for efficiency
- Back-pressure handling

---

## Development Workflows

### Setting Up Development Environment

**Prerequisites:**
```bash
# Bazel (build system)
# Minimum version: 3.7.2
bazel --version

# Python 3.x
python3 --version

# For Android: Android SDK & NDK
# For iOS: Xcode
# For Web: Node.js & npm
```

**Clone and Setup:**
```bash
git clone https://github.com/google/mediapipe.git
cd mediapipe

# Install Python dependencies
pip install -r requirements.txt
```

### Creating a New Calculator

**Location:** Choose appropriate directory:
- `mediapipe/calculators/core/` - Basic operations
- `mediapipe/calculators/image/` - Image processing
- `mediapipe/calculators/audio/` - Audio processing
- `mediapipe/calculators/video/` - Video analysis
- `mediapipe/calculators/util/` - Utilities

**Template:**
```cpp
// my_calculator.h
#ifndef MEDIAPIPE_CALCULATORS_CATEGORY_MY_CALCULATOR_H_
#define MEDIAPIPE_CALCULATORS_CATEGORY_MY_CALCULATOR_H_

#include "mediapipe/framework/calculator_framework.h"

namespace mediapipe {

class MyCalculator : public CalculatorBase {
 public:
  static absl::Status GetContract(CalculatorContract* cc);
  absl::Status Open(CalculatorContext* cc) override;
  absl::Status Process(CalculatorContext* cc) override;
  absl::Status Close(CalculatorContext* cc) override;
};

}  // namespace mediapipe

#endif  // MEDIAPIPE_CALCULATORS_CATEGORY_MY_CALCULATOR_H_
```

```cpp
// my_calculator.cc
#include "mediapipe/calculators/category/my_calculator.h"

namespace mediapipe {

absl::Status MyCalculator::GetContract(CalculatorContract* cc) {
  cc->Inputs().Tag("INPUT").Set<Type>();
  cc->Outputs().Tag("OUTPUT").Set<Type>();
  return absl::OkStatus();
}

absl::Status MyCalculator::Open(CalculatorContext* cc) {
  // Initialization
  return absl::OkStatus();
}

absl::Status MyCalculator::Process(CalculatorContext* cc) {
  // Get input
  const Type& input = cc->Inputs().Tag("INPUT").Get<Type>();

  // Process
  Type output = ProcessData(input);

  // Send output
  cc->Outputs().Tag("OUTPUT").AddPacket(
      MakePacket<Type>(output).At(cc->InputTimestamp()));

  return absl::OkStatus();
}

absl::Status MyCalculator::Close(CalculatorContext* cc) {
  // Cleanup
  return absl::OkStatus();
}

REGISTER_CALCULATOR(MyCalculator);

}  // namespace mediapipe
```

**BUILD File:**
```python
# mediapipe/calculators/category/BUILD

cc_library(
    name = "my_calculator",
    srcs = ["my_calculator.cc"],
    hdrs = ["my_calculator.h"],
    deps = [
        "//mediapipe/framework:calculator_framework",
        "@com_google_absl//absl/status",
    ],
    alwayslink = 1,  # Important: ensures registration
)

cc_test(
    name = "my_calculator_test",
    srcs = ["my_calculator_test.cc"],
    deps = [
        ":my_calculator",
        "//mediapipe/framework:calculator_framework",
        "//mediapipe/framework/port:gtest_main",
    ],
)
```

### Creating a New Task API

**Location:** `mediapipe/tasks/cc/{category}/`

**Structure:**
```
mediapipe/tasks/cc/vision/my_task/
├── BUILD
├── my_task.h              # Public C++ API
├── my_task.cc
├── my_task_graph.h        # Internal graph
├── my_task_graph.cc
├── my_task_test.cc
└── proto/
    └── my_task_options.proto
```

**Pattern:**
1. Define task options in `.proto`
2. Implement graph in `*_graph.cc`
3. Create public API wrapper in `*.h/*.cc`
4. Add platform-specific bindings (Python, Java, iOS, Web)

### Creating a Graph Configuration

**Location:** `mediapipe/graphs/{solution_name}/`

**Template (.pbtxt):**
```protobuf
# Input stream
input_stream: "input_video"

# Nodes
node {
  calculator: "ImageTransformationCalculator"
  input_stream: "IMAGE:input_video"
  output_stream: "IMAGE:transformed_video"
}

node {
  calculator: "TfLiteInferenceCalculator"
  input_stream: "TENSORS:input_tensors"
  output_stream: "TENSORS:output_tensors"
  options: {
    [mediapipe.TfLiteInferenceCalculatorOptions.ext] {
      model_path: "model.tflite"
    }
  }
}

# Output stream
output_stream: "output_video"
```

---

## Build System

### Bazel Basics

**Build a Target:**
```bash
# Build specific target
bazel build //mediapipe/calculators/core:pass_through_calculator

# Build all in directory
bazel build //mediapipe/calculators/core:all

# Build with optimizations
bazel build -c opt //mediapipe/examples/desktop/hello_world
```

**Run Tests:**
```bash
# Run specific test
bazel test //mediapipe/framework:calculator_graph_test

# Run all tests in directory
bazel test //mediapipe/framework:all

# Run with verbose output
bazel test --test_output=all //path/to:test
```

**Common Bazel Options:**
```bash
# Optimization levels
-c opt          # Optimized build
-c dbg          # Debug build (default)

# Platform selection
--config=android     # Android build
--config=ios         # iOS build
--config=macos       # macOS build

# Parallel builds
--jobs=8        # Use 8 parallel jobs

# Verbose output
-s              # Show all commands
```

### Platform-Specific Builds

**Desktop (Linux/macOS/Windows):**
```bash
# Build desktop example
bazel build -c opt //mediapipe/examples/desktop/hello_world

# Run
GLOG_logtostderr=1 bazel-bin/mediapipe/examples/desktop/hello_world/hello_world
```

**Android:**
```bash
# Build Android AAR
bazel build -c opt --config=android_arm64 //mediapipe/tasks/java/...

# Build example APK
bash ./build_android_examples.sh
```

**iOS:**
```bash
# Build iOS framework
bazel build --config=ios //mediapipe/tasks/ios/...

# Build example app
bash ./build_ios_examples.sh
```

**Web:**
```bash
# Build JavaScript
bazel build --config=wasm //mediapipe/tasks/web/...

# Build with optimizations
bazel build -c opt --config=wasm //mediapipe/tasks/web/vision/...
```

**Python Package:**
```bash
# Build and install
python setup.py install --user

# For development
python setup.py develop --user

# With GPU support disabled
MEDIAPIPE_DISABLE_GPU=1 python setup.py install
```

### Docker Builds

**Using Docker:**
```bash
# Build Ubuntu container
docker build -t mediapipe -f Dockerfile.ubuntu .

# Run container
docker run -it mediapipe bash

# Build inside container
docker run -it mediapipe bazel build //mediapipe/examples/desktop/hello_world
```

---

## Testing

### Test Structure

**Test Location Convention:**
- Tests live alongside source files
- Named `{source_name}_test.cc` or `{source_name}_test.py`

**C++ Test Template:**
```cpp
#include "mediapipe/calculators/core/my_calculator.h"
#include "mediapipe/framework/calculator_framework.h"
#include "mediapipe/framework/calculator_runner.h"
#include "mediapipe/framework/port/gtest.h"
#include "mediapipe/framework/port/status_matchers.h"

namespace mediapipe {
namespace {

TEST(MyCalculatorTest, BasicTest) {
  CalculatorGraphConfig graph_config;
  // ... setup graph ...

  CalculatorGraph graph;
  MP_ASSERT_OK(graph.Initialize(graph_config));
  MP_ASSERT_OK(graph.StartRun({}));

  // ... add packets ...

  MP_ASSERT_OK(graph.WaitUntilDone());

  // ... verify outputs ...
}

}  // namespace
}  // namespace mediapipe
```

**Python Test Template:**
```python
import unittest
from mediapipe.python.solutions import hands

class HandsTest(unittest.TestCase):
    def test_initialization(self):
        with hands.Hands() as hands_detector:
            self.assertIsNotNone(hands_detector)

    def test_process(self):
        with hands.Hands() as hands_detector:
            image = # ... load test image ...
            results = hands_detector.process(image)
            # ... verify results ...

if __name__ == '__main__':
    unittest.main()
```

### Running Tests

**Individual Test:**
```bash
bazel test //mediapipe/framework:calculator_graph_test
```

**All Tests in Directory:**
```bash
bazel test //mediapipe/calculators/core:all
```

**With Coverage:**
```bash
bazel coverage //mediapipe/framework:all
```

**Test Data:**
- Place test data in `testdata/` subdirectory
- Reference in BUILD file:
```python
cc_test(
    name = "my_test",
    srcs = ["my_test.cc"],
    data = glob(["testdata/**"]),
    deps = [...],
)
```

---

## Code Conventions

### C++ Style

**Follow Google C++ Style Guide:**
- https://google.github.io/styleguide/cppguide.html

**Key Points:**
- 2-space indentation
- Snake_case for files: `my_calculator.cc`
- PascalCase for classes: `MyCalculator`
- snake_case for functions/variables: `my_function()`
- UPPER_CASE for macros: `MY_MACRO`
- Namespaces: wrap in `namespace mediapipe { ... }`

**Header Guards:**
```cpp
#ifndef MEDIAPIPE_PATH_TO_FILE_H_
#define MEDIAPIPE_PATH_TO_FILE_H_
// ... content ...
#endif  // MEDIAPIPE_PATH_TO_FILE_H_
```

**Status Handling:**
```cpp
// Return status
absl::Status MyFunction() {
  if (error_condition) {
    return absl::InvalidArgumentError("Error message");
  }
  return absl::OkStatus();
}

// Check status
MP_RETURN_IF_ERROR(MyFunction());

// Assign or return
MP_ASSIGN_OR_RETURN(auto result, FunctionReturningStatusOr());
```

**Logging:**
```cpp
#include "mediapipe/framework/port/logging.h"

LOG(INFO) << "Information message";
LOG(WARNING) << "Warning message";
LOG(ERROR) << "Error message";
CHECK(condition) << "Assertion message";
```

### Protocol Buffers

**Style:**
- snake_case for fields
- PascalCase for messages
- Indent: 2 spaces

**Example:**
```protobuf
syntax = "proto2";

package mediapipe;

message MyCalculatorOptions {
  optional float threshold = 1 [default = 0.5];
  optional int32 max_results = 2;
  optional string model_path = 3;
}
```

**Usage in Calculator:**
```cpp
// In calculator options
options: {
  [mediapipe.MyCalculatorOptions.ext] {
    threshold: 0.8
    max_results: 10
  }
}
```

### Python Style

**Follow PEP 8:**
- 4-space indentation
- snake_case for functions/variables
- PascalCase for classes
- Type hints encouraged

**Example:**
```python
from typing import Optional, List
from mediapipe.python import solution_base

class MySolution(solution_base.SolutionBase):
    def __init__(self, threshold: float = 0.5):
        super().__init__()
        self._threshold = threshold

    def process(self, image: np.ndarray) -> Optional[List[Detection]]:
        """Process image and return detections.

        Args:
            image: Input image as numpy array.

        Returns:
            List of detections or None.
        """
        # ... implementation ...
        return results
```

### Bazel BUILD Files

**Conventions:**
- Use `cc_library` for C++ libraries
- Use `cc_binary` for executables
- Use `cc_test` for tests
- Set `alwayslink = 1` for calculator libraries (ensures registration)
- Use `visibility` to control access

**Example:**
```python
package(default_visibility = ["//visibility:public"])

cc_library(
    name = "my_calculator",
    srcs = ["my_calculator.cc"],
    hdrs = ["my_calculator.h"],
    deps = [
        "//mediapipe/framework:calculator_framework",
        "@com_google_absl//absl/status",
    ],
    alwayslink = 1,
)
```

---

## Common Patterns

### Input/Output Stream Patterns

**Single Input/Output:**
```cpp
absl::Status GetContract(CalculatorContract* cc) {
  cc->Inputs().Index(0).Set<Type>();
  cc->Outputs().Index(0).Set<Type>();
  return absl::OkStatus();
}
```

**Tagged Streams:**
```cpp
absl::Status GetContract(CalculatorContract* cc) {
  cc->Inputs().Tag("VIDEO").Set<ImageFrame>();
  cc->Inputs().Tag("AUDIO").Set<AudioBuffer>();
  cc->Outputs().Tag("RESULT").Set<Detection>();
  return absl::OkStatus();
}
```

**Optional Inputs:**
```cpp
absl::Status GetContract(CalculatorContract* cc) {
  cc->Inputs().Tag("REQUIRED").Set<Type>();
  cc->Inputs().Tag("OPTIONAL").Set<Type>().Optional();
  return absl::OkStatus();
}
```

**Multiple Inputs (Same Type):**
```cpp
absl::Status GetContract(CalculatorContract* cc) {
  cc->Inputs().Tag("INPUT").Set<Type>();  // INPUT:0, INPUT:1, ...
  cc->Outputs().Index(0).Set<Type>();
  return absl::OkStatus();
}
```

### Timestamp Handling

**Pass-through Timestamp:**
```cpp
cc->Outputs().Tag("OUTPUT").AddPacket(
    MakePacket<Type>(result).At(cc->InputTimestamp()));
```

**Custom Timestamp:**
```cpp
cc->Outputs().Tag("OUTPUT").AddPacket(
    MakePacket<Type>(result).At(Timestamp(custom_time_us)));
```

**Timestamp from Input:**
```cpp
Timestamp ts = cc->Inputs().Tag("INPUT").Packet().Timestamp();
```

### Side Packets

**Define in Contract:**
```cpp
absl::Status GetContract(CalculatorContract* cc) {
  cc->InputSidePackets().Tag("CONFIG").Set<Config>();
  return absl::OkStatus();
}
```

**Access in Open():**
```cpp
absl::Status Open(CalculatorContext* cc) override {
  config_ = cc->InputSidePackets().Tag("CONFIG").Get<Config>();
  return absl::OkStatus();
}
```

### Calculator Options

**Define Proto:**
```protobuf
message MyCalculatorOptions {
  optional float threshold = 1;
}

extend CalculatorOptions {
  optional MyCalculatorOptions ext = 123456789;  // Unique ID
}
```

**Access in Calculator:**
```cpp
absl::Status Open(CalculatorContext* cc) override {
  const auto& options = cc->Options<MyCalculatorOptions>();
  threshold_ = options.threshold();
  return absl::OkStatus();
}
```

### GPU Support

**GPU Buffer:**
```cpp
#ifdef __APPLE__
#include "mediapipe/gpu/metal_shared_resources.h"
#else
#include "mediapipe/gpu/gl_calculator_helper.h"
#endif

class MyGpuCalculator : public CalculatorBase {
 private:
  mediapipe::GlCalculatorHelper gpu_helper_;
};

absl::Status Open(CalculatorContext* cc) override {
  MP_RETURN_IF_ERROR(gpu_helper_.Open(cc));
  return absl::OkStatus();
}
```

### TensorFlow Lite Integration

**Common Pattern:**
```cpp
#include "mediapipe/calculators/tflite/tflite_inference_calculator.h"

node {
  calculator: "TfLiteInferenceCalculator"
  input_stream: "TENSORS:input_tensors"
  output_stream: "TENSORS:output_tensors"
  options: {
    [mediapipe.TfLiteInferenceCalculatorOptions.ext] {
      model_path: "model.tflite"
      delegate {
        gpu {}  # or xnnpack {} or nnapi {}
      }
    }
  }
}
```

---

## Platform-Specific Considerations

### Android

**Key Files:**
- `mediapipe/java/com/google/mediapipe/` - Java bindings
- `mediapipe/examples/android/` - Example apps

**Build AAR:**
```bash
bazel build --config=android_arm64 //mediapipe/tasks/java/com/google/mediapipe/tasks/vision:objectdetector
```

**JNI Conventions:**
- Native methods in Java classes
- Implementation in `.cc` files with JNI prefix

### iOS

**Key Files:**
- `mediapipe/objc/` - Objective-C wrappers
- `mediapipe/examples/ios/` - Example apps

**Build Framework:**
```bash
bazel build --config=ios //mediapipe/tasks/ios/vision/object_detector:ObjectDetector
```

**Swift Integration:**
- Objective-C classes wrapped for Swift
- Use `MPP` prefix for public classes

### Web

**Key Files:**
- `mediapipe/web/graph_runner/` - Web graph runner
- `mediapipe/tasks/web/` - JavaScript task APIs

**Build WASM:**
```bash
bazel build --config=wasm //mediapipe/tasks/web/vision/object_detector:object_detector
```

**JavaScript API Pattern:**
```javascript
const vision = await FilesetResolver.forVisionTasks(wasmPath);
const objectDetector = await ObjectDetector.createFromOptions(vision, {
  baseOptions: {
    modelAssetPath: modelPath
  }
});
const detections = objectDetector.detect(image);
```

### Python

**Key Files:**
- `mediapipe/python/` - Python bindings
- `mediapipe/tasks/python/` - Task APIs
- `setup.py` - Package configuration

**Install for Development:**
```bash
python setup.py develop --user
```

**API Pattern:**
```python
from mediapipe.tasks import python
from mediapipe.tasks.python import vision

base_options = python.BaseOptions(model_asset_path='model.tflite')
options = vision.ObjectDetectorOptions(base_options=base_options)
detector = vision.ObjectDetector.create_from_options(options)
results = detector.detect(image)
```

---

## Important Files and Directories

### Must-Read Files

1. **CONTRIBUTING.md** - Contribution guidelines
2. **README.md** - Project overview and getting started
3. **mediapipe/framework/calculator_framework.h** - Core framework API
4. **mediapipe/framework/packet.h** - Packet abstraction
5. **.bazelrc** - Build configuration

### Configuration Files

- **WORKSPACE** - External dependencies
- **BUILD.bazel** - Root build rules
- **.bazelversion** - Required Bazel version (3.7.2+)
- **setup.py** - Python package setup
- **requirements.txt** - Python dependencies

### Documentation

- **docs/framework_concepts/** - Framework fundamentals
- **docs/solutions/** - Solution-specific docs
- **docs/getting_started/** - Setup guides

### Examples to Reference

**Hello World:**
- `mediapipe/examples/desktop/hello_world/` - Minimal example

**Vision:**
- `mediapipe/examples/desktop/hand_tracking/` - Complete vision pipeline
- `mediapipe/examples/desktop/object_detection/` - Object detection

**Audio:**
- `mediapipe/examples/desktop/autoflip/` - Audio processing

---

## Things to Avoid

### Common Pitfalls

**1. Modifying Packets**
```cpp
// WRONG - packets are immutable
auto& packet = cc->Inputs().Index(0).Get<Type>();
packet.Modify();  // Will not work!

// RIGHT - create new packet
const auto& input = cc->Inputs().Index(0).Get<Type>();
Type output = ProcessAndCopy(input);
cc->Outputs().Index(0).AddPacket(MakePacket<Type>(output).At(ts));
```

**2. Forgetting alwayslink**
```python
# WRONG - calculator won't be registered
cc_library(
    name = "my_calculator",
    srcs = ["my_calculator.cc"],
    deps = [...],
)

# RIGHT - ensures registration
cc_library(
    name = "my_calculator",
    srcs = ["my_calculator.cc"],
    deps = [...],
    alwayslink = 1,  # Important!
)
```

**3. Incorrect Status Handling**
```cpp
// WRONG - doesn't check status
auto result = FunctionReturningStatus();

// RIGHT - check status
MP_RETURN_IF_ERROR(FunctionReturningStatus());

// OR for StatusOr
MP_ASSIGN_OR_RETURN(auto result, FunctionReturningStatusOr());
```

**4. Memory Leaks in GPU Code**
```cpp
// WRONG - no cleanup
absl::Status Open(CalculatorContext* cc) override {
  gpu_helper_.Open(cc);  // Missing error check
  // Allocate GPU resources
  return absl::OkStatus();
}

// RIGHT - proper cleanup
absl::Status Close(CalculatorContext* cc) override {
  gpu_helper_.RunInGlContext([this] {
    // Free GPU resources
  });
  return absl::OkStatus();
}
```

**5. Blocking Operations in Process()**
```cpp
// WRONG - blocking I/O in Process()
absl::Status Process(CalculatorContext* cc) override {
  std::string data = ReadFromDisk();  // Blocks graph execution!
  // ...
}

// RIGHT - do I/O in Open() or use async calculators
absl::Status Open(CalculatorContext* cc) override {
  preloaded_data_ = ReadFromDisk();
  return absl::OkStatus();
}
```

**6. Not Handling Empty Inputs**
```cpp
// WRONG - assumes input exists
const auto& input = cc->Inputs().Tag("INPUT").Get<Type>();

// RIGHT - check if packet exists
if (cc->Inputs().Tag("INPUT").IsEmpty()) {
  return absl::OkStatus();
}
const auto& input = cc->Inputs().Tag("INPUT").Get<Type>();
```

### Deprecated Patterns

**Avoid Legacy APIs:**
- Use `mediapipe.tasks` instead of `mediapipe.python.solutions`
- Legacy solutions end of support: March 1, 2023
- Prefer Task APIs for new code

**Don't Use:**
```python
# OLD - deprecated
from mediapipe.python.solutions import hands
with hands.Hands() as detector:
    results = detector.process(image)

# NEW - preferred
from mediapipe.tasks.python import vision
detector = vision.HandLandmarker.create_from_options(options)
results = detector.detect(image)
```

---

## Best Practices

### Calculator Development

**1. Single Responsibility**
- Each calculator should do one thing well
- Compose complex behavior using graphs
- Keep calculators reusable

**2. Clear Contracts**
- Document expected input/output types
- Use descriptive tag names
- Validate inputs in GetContract()

**3. Error Handling**
- Always return absl::Status
- Provide descriptive error messages
- Validate inputs early

**4. Testing**
- Write unit tests for each calculator
- Test edge cases (empty inputs, invalid data)
- Use CalculatorRunner for isolated testing

**5. Performance**
- Avoid allocations in hot paths
- Reuse buffers when possible
- Consider GPU acceleration for intensive tasks
- Profile before optimizing

### Graph Design

**1. Modularity**
- Create subgraphs for reusable components
- Use clear naming conventions
- Document graph behavior

**2. Resource Management**
- Limit concurrent operations
- Use flow control (gates, barriers)
- Consider back-pressure

**3. Debugging**
- Add logging calculators for debugging
- Use descriptive stream names
- Visualize graphs before deployment

### Cross-Platform Development

**1. Platform Abstraction**
- Use MediaPipe abstractions (ImageFrame, GpuBuffer)
- Avoid platform-specific code in shared calculators
- Use #ifdef sparingly and document

**2. Testing**
- Test on all target platforms
- Use platform-specific test data paths
- Verify performance on mobile devices

**3. Build Targets**
- Separate platform-specific BUILD targets
- Use `select()` for platform-dependent deps
- Document platform requirements

### Documentation

**1. Code Comments**
- Document non-obvious behavior
- Explain algorithm choices
- Add TODO with context

**2. Proto Documentation**
- Document each field
- Provide example values
- Explain relationships

**3. README Files**
- Add README.md to major directories
- Include usage examples
- Document build/test instructions

---

## Troubleshooting

### Build Issues

**Problem: Bazel version mismatch**
```
ERROR: The project you're trying to build requires Bazel X.Y.Z
```
**Solution:**
```bash
# Check .bazelversion file
cat .bazelversion
# Install correct version
bazelisk  # Uses .bazelversion automatically
```

**Problem: Missing dependencies**
```
ERROR: Target '//...' depends on '@external//:target' which was not found
```
**Solution:**
```bash
# Clean and rebuild
bazel clean --expunge
bazel sync
bazel build //...
```

**Problem: C++ compilation errors**
```
error: no matching function for call to 'MakePacket'
```
**Solution:**
- Check type matches declaration
- Include correct headers
- Verify template parameters

### Runtime Issues

**Problem: Calculator not found**
```
Calculator type "MyCalculator" not registered
```
**Solution:**
- Add `alwayslink = 1` to cc_library in BUILD
- Verify REGISTER_CALCULATOR() in source
- Check calculator is in dependency chain

**Problem: Type mismatch**
```
Packet type mismatch: expected Type1, got Type2
```
**Solution:**
- Verify GetContract() declarations
- Check packet creation uses correct type
- Ensure upstream calculator outputs correct type

**Problem: Timestamp issues**
```
Timestamp mismatch or out of order
```
**Solution:**
- Use cc->InputTimestamp() for consistency
- Ensure timestamp ordering
- Check CalculatorOptions for timestamp offset

### GPU Issues

**Problem: GPU not available**
```
GPU support not available
```
**Solution:**
```bash
# Disable GPU in Python
MEDIAPIPE_DISABLE_GPU=1 python script.py

# Check GPU dependencies in BUILD
deps = [
    "//mediapipe/gpu:gpu_buffer",
    "//mediapipe/gpu:gl_calculator_helper",
]
```

**Problem: Metal/OpenGL errors**
```
Failed to create GPU context
```
**Solution:**
- Verify platform supports GPU
- Check GPU driver installation
- Use CPU fallback for testing

### Python Issues

**Problem: Module not found**
```
ModuleNotFoundError: No module named 'mediapipe'
```
**Solution:**
```bash
# Reinstall package
pip uninstall mediapipe
pip install mediapipe

# Or for development
python setup.py develop --user
```

**Problem: Import errors**
```
ImportError: cannot import name 'Hands'
```
**Solution:**
- Check API version (legacy vs tasks)
- Verify correct import path
- Update to latest version

---

## Quick Reference

### Common Commands

```bash
# Build
bazel build -c opt //mediapipe/examples/desktop/hello_world

# Test
bazel test //mediapipe/framework:calculator_graph_test

# Run
bazel run //mediapipe/examples/desktop/hello_world

# Clean
bazel clean

# Full clean
bazel clean --expunge

# Python install
python setup.py install --user

# Android build
bazel build --config=android_arm64 //mediapipe/tasks/java/...

# iOS build
bazel build --config=ios //mediapipe/tasks/ios/...

# Web build
bazel build --config=wasm //mediapipe/tasks/web/...
```

### File Templates

**Calculator:**
- Header: `mediapipe/calculators/*/my_calculator.h`
- Source: `mediapipe/calculators/*/my_calculator.cc`
- Test: `mediapipe/calculators/*/my_calculator_test.cc`
- BUILD: Add cc_library with alwayslink=1

**Graph:**
- Config: `mediapipe/graphs/*/my_graph.pbtxt`
- Example: `mediapipe/examples/desktop/my_solution/`

**Task:**
- API: `mediapipe/tasks/cc/{category}/my_task.{h,cc}`
- Graph: `mediapipe/tasks/cc/{category}/my_task_graph.cc`
- Proto: `mediapipe/tasks/cc/{category}/proto/my_task_options.proto`

### Useful Links

- **Official Docs:** https://developers.google.com/mediapipe
- **GitHub:** https://github.com/google/mediapipe
- **Slack:** https://mediapipe.page.link/joinslack
- **Stack Overflow:** Tag `mediapipe`
- **YouTube:** https://www.youtube.com/c/MediaPipe

---

## Recent Changes and Current Focus

### API3 Development (In Progress)
- New graph, stream, and side_packet APIs
- Interoperability layer with API2
- Migration guides forthcoming

### LLM Integration (Active)
- Web LLM refactoring
- Image generation tasks
- SRQ configuration options

### What to Focus On

**For New Features:**
- Use API3 where possible
- Follow Task API patterns
- Add comprehensive tests
- Document thoroughly

**For Bug Fixes:**
- Check if issue affects multiple platforms
- Add regression test
- Update relevant documentation

**For Refactoring:**
- Maintain backward compatibility
- Update tests
- Document breaking changes

---

**This guide is a living document. Update it as the codebase evolves.**

Last updated: 2025-11-17
Next review: When significant architecture changes occur

# MediaPipe Repository Status Report

**Generated:** 2025-11-17
**Branch:** claude/document-repo-status-01YWxBEsmPshcmuxBC4sJVfP

---

## Executive Summary

**MediaPipe** is Google's open-source, production-grade framework for building **on-device machine learning pipelines** optimized for real-time inference across mobile, web, desktop, and edge devices. The repository is mature, actively maintained, and contains a comprehensive ecosystem of vision, audio, text, and generative AI solutions.

**Current State:** Stable with active API evolution (API3 development) and LLM feature integration.

---

## Repository Purpose

### Primary Mission
Enable developers to build and deploy multimodal ML applications across all platforms with:
- **Pre-trained models** ready for immediate use
- **Customizable solutions** adaptable to specific needs
- **Efficient on-device inference** with optimized performance
- **Cross-platform deployment** (Android, iOS, Web, Desktop, Edge, IoT)

### Core Capabilities
1. **Vision Tasks**: Face detection/mesh, hand tracking, pose estimation, object detection, image segmentation, holistic tracking, gesture recognition
2. **Text Tasks**: Classification, embedding, language detection
3. **Audio Tasks**: Classification, embedding
4. **GenAI Tasks**: Image generation with LLMs
5. **Framework**: Low-level graph-based pipeline construction for custom solutions

### Technology Stack
- **Languages**: C++ (core), Python, JavaScript/TypeScript, Java, Objective-C
- **ML Framework**: TensorFlow Lite (primary inference engine)
- **Build System**: Bazel (492 BUILD files)
- **GPU Support**: OpenGL, Metal, WebGPU, EGL
- **Architecture**: Directed Acyclic Graph (DAG) with streaming data packets

---

## Repository Contents

### Directory Structure

```
mediapipe/
├── framework/           # Core graph execution engine (1,562 files)
│   ├── calculator_graph.cc      # Main DAG controller
│   ├── calculator_base.h        # Base class for processors
│   ├── packet.h                 # Data container abstraction
│   └── ...30+ test files
├── calculators/         # Processing components (9 categories)
│   ├── core/           # Basic operations (mux, gate, flow control)
│   ├── image/          # Image transformations
│   ├── audio/          # Audio processing
│   ├── tensor/         # Tensor operations
│   ├── tflite/         # TFLite inference
│   └── video/          # Video analysis
├── tasks/              # High-level APIs (Vision, Text, Audio, GenAI)
│   ├── cc/             # C++ implementation
│   ├── python/         # Python bindings
│   ├── java/           # Java/Android bindings
│   ├── ios/            # iOS implementations
│   └── web/            # JavaScript/Web implementations
├── modules/            # Reusable ML subgraphs (11+ modules)
│   ├── face_detection/
│   ├── face_landmark/
│   ├── hand_landmark/
│   ├── pose_landmark/
│   └── objectron/
├── graphs/             # Complete solution pipelines (19 solutions)
├── python/solutions/   # Legacy high-level Python APIs
├── examples/           # Reference implementations
│   ├── desktop/        # C++ examples (20+ solutions)
│   ├── android/        # Android Studio projects
│   ├── ios/            # Xcode projects
│   └── coral/          # Edge TPU examples
├── model_maker/        # Model customization tools
├── gpu/                # GPU acceleration (OpenGL, Metal, WebGPU)
├── util/               # Utilities (rendering, audio, tracking)
├── docs/               # Documentation (framework concepts, solutions)
└── third_party/        # External dependencies
```

### Key Components

**Framework (Production-Ready)**
- Graph execution engine with custom scheduler
- Packet-based data flow with timestamps
- Calculator contract validation
- Extensive test coverage (30+ test files)
- Thread-safe execution with resource pooling

**Solutions Available**
- Face Detection, Face Mesh (468 landmarks)
- Hand Tracking, Gesture Recognition
- Pose Tracking (33 keypoints)
- Holistic Tracking (face + hands + pose)
- Object Detection (2D/3D)
- Image/Video Segmentation
- Iris Tracking
- Hair Segmentation
- AutoFlip (intelligent video reframing)
- Image Generation (LLM-based)

**Platform Support**
- Mobile: Android (ARM/ARM64), iOS
- Web: JavaScript/WebAssembly (browsers)
- Desktop: Linux, Windows, macOS
- Edge: Coral TPU, Raspberry Pi, IoT devices

---

## What's Been Done

### Recently Completed Work (Last 30 Commits)

**API Evolution (API3 Development)**
- ✅ API3 graph, stream, and side_packet implementation
- ✅ API2/API3 interoperability layer
- ✅ Contract validator for API3
- ✅ Calculator timestamp offset consistency (default to 0 for API2 compatibility)
- ✅ Extracted reusable components from API2 graph builder

**LLM Integration**
- ✅ Web LLM refactoring for newer code paths
- ✅ LlmTaskRunner made internal
- ✅ SRQ config option added to TransformerParams proto
- ✅ Image generation support

**Build & Tooling Improvements**
- ✅ Dropped duplicated Android manifest file
- ✅ OpenCL library dependencies declared
- ✅ Desktop folder README.md and BUILD updates
- ✅ License header additions
- ✅ Post-release version bump

**Performance Optimizations**
- ✅ Avoided creating unused StatusRep objects in CalculatorNode::ProcessNode
- ✅ Reduced status representations in StatusStop() calls
- ✅ ThreadPoolExecutorOptions made callable from Java/Kotlin

**Developer Experience**
- ✅ BERT tokenizer made visible to Protostar project
- ✅ ImmediateMuxCalculator timestamp bound processing option added
- ✅ Image API unnecessary chunk removal

### Historical Achievements

**Core Framework**
- Mature, production-tested DAG execution engine
- 2,105 C++ source files with comprehensive testing
- 330 Protocol Buffer definitions for configuration
- Cross-platform GPU support (OpenGL, Metal, WebGPU)

**Solutions Ecosystem**
- 20+ vision solutions implemented and tested
- 3+ text processing solutions
- Audio classification and embedding
- Model Maker for custom model training

**Platform Coverage**
- Python package with pip installation
- Android AAR libraries
- iOS framework/CocoaPods
- JavaScript NPM packages
- Native C++ libraries

**Documentation**
- Official docs at developers.google.com/mediapipe
- Framework concepts documentation
- Per-solution guides and tutorials
- Example applications for each platform
- API reference generation

---

## What's Working

### Production-Ready Components ✅

**Framework Core**
- Graph execution engine: Stable, well-tested
- Calculator ecosystem: 9 categories with extensive coverage
- Packet abstraction: Efficient, immutable data flow
- Scheduling: Parallel execution with proper synchronization
- Resource management: Pooling and efficient memory usage

**Vision Tasks (All Platforms)**
- Face detection and landmark tracking
- Hand pose estimation (21 keypoints)
- Body pose tracking (33 keypoints)
- Object detection and tracking
- Image segmentation
- Gesture recognition
- Holistic tracking (combined face/hand/pose)

**Cross-Platform Deployment**
- Android: AAR libraries, example apps
- iOS: Framework, CocoaPods, example apps
- Web: JavaScript/WASM, NPM packages
- Desktop: Native libraries, C++/Python examples
- Edge: Coral TPU support, Raspberry Pi

**Build Infrastructure**
- Bazel build system: Fully functional
- Docker containers: Ubuntu, aarch64, x86_64
- Python setup.py: pip-installable
- Platform-specific scripts: Android, iOS, Desktop builds

**GPU Acceleration**
- OpenGL: Cross-platform graphics
- Metal: Apple device optimization
- WebGPU: Browser-based acceleration
- EGL/EAGL: Mobile GPU support

**Testing**
- Unit tests: Hundreds across codebase
- Integration tests: Per-solution testing
- Platform-specific tests: Android, iOS, Web
- Continuous integration: GitHub Actions

---

## What's Not Working / Known Issues

### Areas Under Active Development ⚠️

**API3 Migration (In Progress)**
- New API still being finalized
- Interoperability layer being built
- Some inconsistencies being resolved
- Migration path for existing code needed

**LLM Features (Evolving)**
- Web LLM code paths being refactored
- Internal APIs changing (LlmTaskRunner)
- Not yet stable for production LLM use
- Documentation may be incomplete

### Potential Issues Identified

**Technical Debt**
- 31 TODO/FIXME/HACK comments in codebase
- Some legacy code paths maintained for compatibility
- Duplicate functionality between API2 and API3
- Internal changes without public descriptions (opaque commits)

**Documentation Gaps**
- Primary docs moved to external site (developers.google.com)
- Local documentation may be outdated
- API3 documentation incomplete
- Some recent features lack user-facing guides

**Build Complexity**
- Bazel learning curve for new contributors
- Platform-specific build scripts can be fragile
- Dependency management across platforms challenging
- Docker builds require significant resources

**Legacy Support Burden**
- Legacy solutions (Python mediapipe.solutions.*) maintained as-is
- End of support announced March 1, 2023 for some solutions
- Migration path from legacy to Tasks API required
- Backward compatibility constraints

---

## What's Left to Do

### Short-Term Priorities (Next 1-3 Months)

**API3 Completion** 🎯
- [ ] Finalize API3 specification
- [ ] Complete API2-to-API3 migration guide
- [ ] Ensure full feature parity with API2
- [ ] Update all examples to demonstrate API3
- [ ] Deprecation timeline for API2

**LLM Feature Stabilization** 🎯
- [ ] Complete Web LLM refactoring
- [ ] Stabilize LlmTaskRunner API
- [ ] Add comprehensive LLM examples
- [ ] Document SRQ configuration options
- [ ] Performance benchmarks for LLM tasks

**Documentation Updates** 📚
- [ ] Update local documentation to match developers.google.com
- [ ] Create API3 comprehensive guide
- [ ] Document recent features (SRQ, ImmediateMux options)
- [ ] Update platform-specific setup guides
- [ ] Create migration guides (legacy → Tasks API)

**Code Quality** 🧹
- [ ] Address TODO/FIXME comments (31 identified)
- [ ] Add public descriptions to recent commits
- [ ] Refactor duplicate code between API versions
- [ ] Improve error messages and debugging support
- [ ] Performance profiling and optimization

### Medium-Term Goals (3-6 Months)

**New Features**
- [ ] Additional LLM-based tasks (text generation, multimodal)
- [ ] Enhanced model customization in Model Maker
- [ ] More pre-trained models for common use cases
- [ ] Improved GPU utilization and performance
- [ ] WebGPU optimization for web deployments

**Platform Expansion**
- [ ] Enhanced IoT/embedded device support
- [ ] Server-side inference optimization
- [ ] Cloud deployment options
- [ ] Edge TPU optimization
- [ ] ARM64 desktop support improvements

**Developer Experience**
- [ ] Simplified build configuration
- [ ] Better error diagnostics
- [ ] Improved debugging tools
- [ ] IDE integration guides
- [ ] More interactive tutorials

**Testing & Quality**
- [ ] Increase test coverage (unit, integration)
- [ ] Add performance regression tests
- [ ] Cross-platform compatibility tests
- [ ] Automated visual regression testing
- [ ] Load/stress testing for production scenarios

### Long-Term Vision (6-12 Months)

**Architecture Evolution**
- [ ] Modular framework redesign (if needed for API3)
- [ ] Improved streaming performance
- [ ] Better multi-device orchestration
- [ ] Enhanced model versioning/management
- [ ] Plugin architecture for community extensions

**Ecosystem Growth**
- [ ] Community-contributed calculators/solutions
- [ ] Third-party model integration
- [ ] Marketplace for custom models
- [ ] Integration with popular ML frameworks
- [ ] Enterprise support options

**Performance & Scale**
- [ ] Multi-GPU support
- [ ] Distributed inference
- [ ] Model compression techniques
- [ ] Dynamic model loading
- [ ] Adaptive quality/performance tradeoffs

---

## What to Do Next

### Immediate Actions (Today/This Week) 🚀

1. **Complete API3 Documentation**
   - Write comprehensive API3 migration guide
   - Document breaking changes from API2
   - Create API3 best practices guide
   - Update all code examples

2. **Clean Up Recent Commits**
   - Add public descriptions to "No public description" commits
   - Document internal changes that affect public API
   - Update CHANGELOG with recent features

3. **Address Critical TODOs**
   - Review 31 TODO/FIXME comments
   - Prioritize by impact (public API > internal)
   - Create GitHub issues for complex items
   - Fix quick wins immediately

4. **LLM Feature Documentation**
   - Document SRQ configuration
   - Create LLM task examples (all platforms)
   - Write performance tuning guide
   - Publish API stability roadmap

5. **Developer Onboarding**
   - Create CONTRIBUTING.md improvements
   - Write "Your First Calculator" tutorial
   - Document common build issues/solutions
   - Set up development environment guide

### Next Sprint (2-4 Weeks) 📋

1. **API3 Feature Completion**
   - Finish remaining API3 calculator implementations
   - Complete contract validation coverage
   - Performance benchmark API2 vs API3
   - Community feedback collection

2. **Testing Enhancement**
   - Add integration tests for API3
   - Cross-platform compatibility matrix
   - Performance regression test suite
   - Automated visual regression tests

3. **Build System Improvements**
   - Simplify Bazel configuration
   - Optimize build times (caching, parallelization)
   - Docker build optimization
   - CI/CD pipeline improvements

4. **Community Engagement**
   - Respond to GitHub issues
   - Review and merge pending PRs
   - Update Slack/discussion forums
   - Plan community office hours

### Strategic Initiatives (Next Quarter) 🎯

1. **LLM Platform Expansion**
   - Multi-modal LLM support (text+image+audio)
   - Streaming LLM inference
   - Fine-tuning integration
   - LLM model zoo expansion

2. **Performance Optimization**
   - GPU utilization profiling
   - Memory usage optimization
   - Startup time reduction
   - Model inference acceleration

3. **Developer Tools**
   - Visual graph debugger
   - Performance profiler UI
   - Model testing framework
   - Solution templates/generators

4. **Documentation Overhaul**
   - Interactive tutorials
   - Video walkthroughs
   - Architecture deep-dives
   - Real-world case studies

---

## Recommendations

### For Current Development

**Priority 1: Stabilize API3** ⭐⭐⭐
- API changes create the most user friction
- Clear migration path essential
- Documentation must be comprehensive
- Deprecation timeline should be communicated early

**Priority 2: LLM Feature Clarity** ⭐⭐
- LLM is high-interest area
- Users need stable APIs
- Examples drive adoption
- Performance benchmarks build confidence

**Priority 3: Technical Debt** ⭐⭐
- TODO comments indicate deferred work
- Opaque commit messages hinder collaboration
- Duplicate code increases maintenance burden
- Address before accumulating more debt

### For Future Planning

**Focus on Developer Experience**
- Easier onboarding = more community contributions
- Better docs = fewer support requests
- Clear examples = faster adoption
- Good tooling = higher productivity

**Balance Innovation and Stability**
- New features attract users (LLM, GenAI)
- Stable APIs retain users (production deployments)
- Backward compatibility reduces churn
- Migration tools ease transitions

**Invest in Testing**
- Comprehensive tests enable faster iteration
- Cross-platform tests prevent regressions
- Performance tests maintain quality
- Visual tests catch subtle bugs

**Grow the Ecosystem**
- Community contributions extend reach
- Third-party models add value
- Plugin architecture enables innovation
- Enterprise support drives adoption

---

## Conclusion

MediaPipe is a **mature, production-ready framework** with a strong foundation and active development. The codebase is well-structured, comprehensively tested, and successfully deployed across multiple platforms.

**Current Strengths:**
- Robust core framework
- Extensive solution library
- Cross-platform support
- Active development

**Near-Term Focus:**
- API3 completion and documentation
- LLM feature stabilization
- Technical debt reduction
- Developer experience improvements

**Success Indicators:**
- Clear API3 migration path published
- LLM examples available for all platforms
- TODO count reduced by 50%
- Build time improved by 20%
- Documentation completeness > 95%

The repository is in excellent condition for continued innovation while maintaining production stability. Recommended next step: **Prioritize API3 documentation and LLM feature stabilization** to capitalize on recent development momentum.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Next Review:** 2025-12-17

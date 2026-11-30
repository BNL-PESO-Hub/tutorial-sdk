# API Usage Example

```python
from tutorial_sdk import LocalBuilder, TutorialProject

project = TutorialProject.load("tutorial.yml")

report = project.validate(strict=True)
if not report.passed:
    print(report.render_json())

# ensure Docker is running
build_result = project.build(image="my-org/my-tutorial:v1.0")
# build() calls LocalBuilder.prepare() automatically before invoking Docker.
# To generate and inspect the artifacts on disk without running Docker:
#
#   builder = LocalBuilder(project.spec, project.root)
#   builder.prepare(image="my-org/my-tutorial:v1.0")
#
# To inject custom Dockerfile instructions, use build.custom_sections in
# tutorial.yml (or tutorial_sdk.builder.DockerBuilder for a hand-written file).
print(build_result.image, build_result.status)

# run the tutorial container
project.run(image="my-org/my-tutorial:v1.0")
```

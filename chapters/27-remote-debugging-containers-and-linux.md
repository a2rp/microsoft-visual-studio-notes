# Chapter 27: Remote Debugging, Containers, and Linux

Visual Studio can support debugging beyond a local Windows process, including certain container, Linux, and remote scenarios. The exact workflow depends on your project type, installed workload, container runtime, network setup, and target machine. Start with a local reproducible project, then add remote complexity one step at a time.

## Learning goals

- Explain the difference between local and remote debugging.
- Understand a container image, container, port, and mounted source at a high level.
- Identify prerequisites for Linux/container debugging.
- Avoid exposing debug endpoints or credentials.

## Containers in brief

A container image packages an application and its runtime dependencies. A container is a running instance of an image. Ports can be mapped from a host to a container; a host port such as 8080 may forward to an application port inside the container. Containers are isolated processes, not full virtual machines, and still rely on the host kernel.

A Dockerfile describes how to build an image. Keep it small, use trusted base images, avoid copying secrets into image layers, and run as a non-root user when practical. The exact best practices depend on the runtime and deployment platform.

## Local container workflow

1. Install the container tools required by your current Visual Studio/project documentation.
2. Add or inspect the generated Dockerfile/container configuration.
3. Build the image and run a local container.
4. Map only the ports needed for development.
5. Attach the Visual Studio debugger using the supported project workflow.
6. Reproduce the same behavior outside the debugger before concluding it is fixed.

Visual Studio may generate compose or container support for some project templates. Review generated files; a template's defaults may not suit production.

## Remote and Linux debugging

Remote debugging requires compatible debugger components, permissions, network reachability, matching binaries/symbols, and a supported target. Do not expose a debugger service directly to the public internet. Use a trusted private network or approved secure tunnel and restrict access. Stop the remote debugging service when it is not needed.

For Linux targets, check distribution, runtime, architecture, and debugger compatibility. Differences in case-sensitive file systems, native dependencies, environment variables, and path separators can make code behave differently than on Windows.

## Common problems

- **Container fails to start:** inspect container logs, entry point, environment, and port mapping.
- **App starts but cannot be reached:** confirm the process listens on the expected interface/port and the host port is mapped correctly.
- **Debugger cannot attach:** verify debugger compatibility, permissions, network path, and matching symbols.
- **Works on Windows but fails on Linux:** check case-sensitive paths, native dependencies, line endings, and environment variables.
- **Secrets appear in image:** remove them from the build context and image history, rotate exposed credentials, and use runtime secret injection.

## Exercises

1. Explain image vs. container in your own words.
2. Run a sample container locally and record host port and container port.
3. Inspect a Dockerfile and identify its base image, copied files, and start command.
4. Find whether your app assumes case-insensitive file paths.
5. Write a short secure checklist for a remote debugging session.

### Exercise answers

1. An image is a packaged template; a container is a running instance created from that image.
2. Port values depend on configuration. Record the mapping reported by your container tool and verify it with a local request.
3. Dockerfile instructions such as `FROM`, `COPY`, and `ENTRYPOINT` commonly show those details, though multi-stage files may have several stages.
4. Search for file names and paths whose capitalization differs between source and references; verify them on a case-sensitive environment.
5. Use a private approved network, least-privilege access, matching symbols, no public debug port, and stop the debugger service afterward.

## Challenge: diagnose a container-only failure

A web app works on your Windows machine but returns an error in a Linux container because a template file cannot be found. Diagnose the cause, fix the path, and add a verification step that runs in CI or a Linux environment.

### Challenge solution

Linux paths are commonly case-sensitive. Compare the file's actual capitalization with every path reference, correct the mismatch, and include the file in the container build context. Rebuild the image from a clean state and run the relevant test or request in the container. A CI job on Linux can catch future casing errors.

## Chapter checklist

- [ ] I understand container images and running containers.
- [ ] I verify port mappings and container logs.
- [ ] I know remote debugging needs secure network and compatible tooling.
- [ ] I never include secrets in the image or expose debugger ports publicly.

## Further reading

- [Visual Studio container tools](https://learn.microsoft.com/visualstudio/containers/)
- [Docker support in Visual Studio](https://learn.microsoft.com/visualstudio/containers/overview)
- [Remote debugging in Visual Studio](https://learn.microsoft.com/visualstudio/debugger/remote-debugging)
- [Docker documentation](https://docs.docker.com/)

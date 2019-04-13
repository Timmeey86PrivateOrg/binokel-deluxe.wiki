# Introduction
See [ADR6](ADR6%3A-Distribution-of-Configuration-Settings%3A-Settings-Clusters).
Settings are stored in one or more settings classes per module. Each settings class is just a class with public properties which implements an empty interface. The core module will use Reflections to find classes which implement this interface and will automatically fill them from a configuration file.

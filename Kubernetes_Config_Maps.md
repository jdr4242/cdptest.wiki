# Kubernetes Config Maps

## Overview of ConfigMap

The ConfigMap API resource holds key-value pairs of configuration data
that can be consumed in pods or used to store configuration data for
system components such as controllers.

Note: ConfigMaps are not intended to act as a replacement for a
properties file. ConfigMaps are intended to act as a reference to
multiple properties files. You can think of them as way to represent
something similar to the /etc directory, and the files within, on a
Linux computer. One example of this model is creating Kubernetes Volumes
from ConfigMaps, where each data item in the ConfigMap becomes a new
file.

Consider the following example:

    kind: ConfigMap
    apiVersion: v1
    metadata:
      creationTimestamp: 2016-02-18T19:14:38Z
      name: example-config
      namespace: default
    data:
      example.property.1: hello
      example.property.2: world
      example.property.file: |-
        property.1=value-1
        property.2=value-2
        property.3=value-3

The`data`field contains the configuration data. As you can see,
ConfigMaps can be used to hold fine-grained information like individual
properties or coarse-grained information like the contents of
configuration files.

Configuration data can be consumed in pods in a variety of ways.
ConfigMaps can be used to:

1.  Populate the values of environment variables
2.  Set command-line arguments in a container
3.  Populate config files in a volume

Both users and system components may store configuration data in
ConfigMap.

## Creating ConfigMaps

You can use the`kubectl create configmap`command to create configmaps
easily from literal values, files, or directories.

Let’s take a look at some different ways to create a ConfigMap:

### Creating from directories

Say that we have a directory with some files that already contain the
data we want to populate a ConfigMap with:

    $ ls docs/user-guide/configmap/kubectl/
    game.properties
    ui.properties

    $ cat docs/user-guide/configmap/kubectl/game.properties
    enemies=aliens
    lives=3
    enemies.cheat=true enemies.cheat.level=noGoodRotten
    secret.code.passphrase=mypassphrase
    secret.code.allowed=true secret.code.lives=30

    $ cat docs/user-guide/configmap/kubectl/ui.properties
    color.good=purple
    color.bad=yellow
    allow.textmode=true how.nice.to.look=fairlyNice

The`kubectl create configmap`command can be used to create a ConfigMap
holding the content of each file in this directory:

    $ kubectl create configmap game-config --from-file=docs/user-guide/configmap/kubectl

When`--from-file`points to a directory, each file directly in that
directory is used to populate a key in the ConfigMap, where the name of
the key is the filename, and the value of the key is the content of the
file.

Let’s take a look at the ConfigMap that this command created:

    $ kubectl describe configmaps game-config
    Name:           game-config
    Namespace:      default
    Labels:         <none>
    Annotations:    <none>

    Data
    ====
    game.properties:        121 bytes
    ui.properties:          83 bytes

You can see the two keys in the map are created from the filenames in
the directory we pointed kubectl to. Since the content of those keys may
be large, in the output of`kubectl describe`, you’ll see only the names
of the keys and their sizes.

If we want to see the values of the keys, we can simply`kubectl get`the
resource:

    $ kubectl get configmaps game-config -o yaml

    apiVersion: v1
    data:
      game.properties: |-
        enemies=aliens
        lives=3
        enemies.cheat=true
        enemies.cheat.level=noGoodRotten
        secret.code.passphrase=mypassphrase
        secret.code.allowed=true
        secret.code.lives=30
      ui.properties: |
        color.good=purple
        color.bad=yellow
        allow.textmode=true
        how.nice.to.look=fairlyNice
    kind: ConfigMap
    metadata:
      creationTimestamp: 2016-02-18T18:34:05Z
      name: game-config
      namespace: default
      resourceVersion: "407"-
      selfLink: /api/v1/namespaces/default/configmaps/game-config
      uid: 30944725-d66e-11e5-8cd0-68f728db1985

### Creating from files

We can also pass`--from-file`a specific file, and pass it multiple times
to kubectl. The following command yields equivalent results to the above
example:

    $ kubectl create configmap game-config-2 --from-file=docs/user-guide/configmap/kubectl/game.properties --from-file=docs/user-guide/configmap/kubectl/ui.properties

    $ kubectl get configmaps game-config-2 -o yaml

    apiVersion: v1
    data:
      game.properties: |-
        enemies=aliens
        lives=3
        enemies.cheat=true
        enemies.cheat.level=noGoodRotten
        secret.code.passphrase=mypassphrase
        secret.code.allowed=true
        secret.code.lives=30
      ui.properties: |
        color.good=purple
        color.bad=yellow
        allow.textmode=true
        how.nice.to.look=fairlyNice
    kind: ConfigMap
    metadata:
      creationTimestamp: 2016-02-18T18:52:05Z
      name: game-config-2
      namespace: default
      resourceVersion: "516"
      selfLink: /api/v1/namespaces/default/configmaps/game-config-2
      uid: b4952dc3-d670-11e5-8cd0-68f728db1985

We can also set the key to use for an individual file
with`--from-file`by passing an expression
of`key=value`:`--from-file=game-special-key=docs/user-guide/configmap/kubectl/game.properties`:

    $ kubectl create configmap game-config-3 --from-file=game-special-key=docs/user-guide/configmap/kubectl/game.properties

    $ kubectl get configmaps game-config-3 -o yaml

    apiVersion: v1
    data:
      game-special-key: |-
        enemies=aliens
        lives=3
        enemies.cheat=true
        enemies.cheat.level=noGoodRotten
        secret.code.passphrase=mypassphrase
        secret.code.allowed=true
        secret.code.lives=30
    kind: ConfigMap
    metadata:
      creationTimestamp: 2016-02-18T18:54:22Z
      name: game-config-3
      namespace: default
      resourceVersion: "530"
      selfLink: /api/v1/namespaces/default/configmaps/game-config-3
      uid: 05f8da22-d671-11e5-8cd0-68f728db1985

### Creating from literal values

It is also possible to supply literal values for ConfigMaps
using`kubectl create configmap`. The`--from-literal`option takes
a`key=value`syntax that allows literal values to be supplied directly on
the command line:

    $ kubectl create configmap special-config --from-literal=special.how=very --from-literal=special.type=charm

    $ kubectl get configmaps special-config -o yaml

    apiVersion: v1
    data:
      special.how: very
      special.type: charm
    kind: ConfigMap
    metadata:
      creationTimestamp: 2016-02-18T19:14:38Z
      name: special-config
      namespace: default
      resourceVersion: "651"
      selfLink: /api/v1/namespaces/default/configmaps/special-config
      uid: dadce046-d673-11e5-8cd0-68f728db1985

### Code snippet for Chef recipe to populate configmaps

![](attachments/810910956/810910952.png)

### Code snippet for Ansible role to populate configmaps

![](attachments/810910956/810910953.png)

## Attachments:

![](images/icons/bullet_blue.gif) [image2017-3-23
10:28:56.png](attachments/810910956/810910952.png) (image/png)  
![](images/icons/bullet_blue.gif) [image2017-3-23
10:30:46.png](attachments/810910956/810910953.png) (image/png)  

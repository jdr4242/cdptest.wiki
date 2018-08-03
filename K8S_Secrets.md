# K8S Secrets

# Secrets

Objects of type`secret`are intended to hold sensitive information, such
as passwords, OAuth tokens, and ssh keys. Putting this information in
a`secret`is safer and more flexible than putting it verbatim in
a`pod`definition or in a docker image.

## Overview of Secrets

A Secret is an object that contains a small amount of sensitive data
such as a password, a token, or a key. Such information might otherwise
be put in a Pod specification or in an image; putting it in a Secret
object allows for more control over how it is used, and reduces the risk
of accidental exposure.

Users can create secrets, and the system also creates some secrets.

To use a secret, a pod needs to reference the secret. A secret can be
used with a pod in two ways: as files in avolumemounted on one or more
of its containers, or used by kubelet when pulling images for the pod.

### Built-in Secrets

#### Service Accounts Automatically Create and Attach Secrets with API Credentials

Kubernetes automatically creates secrets which contain credentials for
accessing the API and it automatically modifies your pods to use this
type of secret.

The automatic creation and use of API credentials can be disabled or
overridden if desired. However, if all you need to do is securely access
the apiserver, this is the recommended workflow.

See theService Accountdocumentation for more information on how Service
Accounts work.

### Creating your own Secrets

#### Creating a Secret Using kubectl create secret

Say that some pods need to access a database. The username and password
that the pods should use is in the
files`./username.txt`and`./password.txt`on your local machine.

    # Create files needed for rest of example.
    $ echo -n "admin" > ./username.txt
    $ echo -n "mypwd" > ./password.txt

The`kubectl create secret`command packages these files into a Secret and
creates the object on the Apiserver.

    $ kubectl create secret generic db-user-pass --from-file=./username.txt --from-file=./password.txt
    secret "db-user-pass" created

You can check that the secret was created like this:

    $ kubectl get secrets
    NAME                  TYPE                                  DATA      AGE
    db-user-pass          Opaque                                2         51s

    $ kubectl describe secrets/db-user-pass
    Name:       db-user-pass
    Namespace:  default
    Labels:     <none>
    Annotations:    <none>

    Type:   Opaque

    Data
    ====
    password.txt:   13 bytes
    username.txt:   6 bytes

Note that neither`get`nor`describe`shows the contents of the file by
default. This is to protect the secret from being exposed accidentally
to someone looking or from being stored in a terminal log.

See[decoding a
secret](https://kubernetes.io/docs/user-guide/secrets/#decoding-a-secret)for
how to see the contents.

#### Creating a Secret Manually

You can also create a secret object in a file first, in json or yaml
format, and then create that object.

Each item must be base64 encoded:

    $ echo -n "admin" | base64
    YWRtaW4=
    $ echo -n "mypwd" | base64
    bXlwd2QK

Now write a secret object that looks like this:

    apiVersion: v1
    kind: Secret
    metadata:
      name: mysecret
    type: Opaque
    data:
      username: YWRtaW4=
      password: bXlwd2QK

The data field is a map. Its keys must
match[`DNS_SUBDOMAIN`](https://github.com/kubernetes/kubernetes/tree/master/docs/design/identifiers.md),
except that leading dots are also allowed. The values are arbitrary
data, encoded using base64.

Create the secret
using[`kubectl create`](https://kubernetes.io/docs/user-guide/kubectl/kubectl_create/):

    $ kubectl create -f ./secret.yaml
    secret "mysecret" created

**Encoding Note:** The serialized JSON and YAML values of secret data are
encoded as base64 strings. Newlines are not valid within these strings
and must be omitted. When using the`base64`utility on Darwin/OS X users
should avoid using the`-b`option to split long lines. Conversely Linux
users*should*add the option`-w 0`to`base64`commands.

#### Decoding a Secret

Get back the secret created in the previous section:

    $ kubectl get secret mysecret -o yaml
    apiVersion: v1
    data:
      username: YWRtaW4=
      password: bXlwd2QK
    kind: Secret
    metadata:
      creationTimestamp: 2016-01-22T18:41:56Z
      name: mysecret
      namespace: default
      resourceVersion: "164619"
      selfLink: /api/v1/namespaces/default/secrets/mysecret
      uid: cfee02d6-c137-11e5-8d73-42010af00002
    type: Opaque

Decode the password field:

    $ echo "bXlwd2QK" | base64 --decode
    mypwd

#### Code snippet for Chef recipe to populate Secrets

    execute "kubectl-create-secret" do  

       command "~/kubectl create -f secret.yaml" 

    end

#### Code snippet for Ansible role to populate Secrets

command : ~/kubectl create -f secret.yaml

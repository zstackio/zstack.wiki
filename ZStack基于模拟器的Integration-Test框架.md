## 前言

作为产品型的IaaS项目，ZStack非常重视测试，我们要求每个功能、用户场景都有对应的测试用例覆盖。ZStack的测试有多种维度，本文介绍后端Java开发人员使用的基于模拟器的Integration Test框架。

ZStack的运行过程中，实际上是管理节点进程(Java编写)通过HTTP PRC调用控制部署在数据中心各物理设备上的Agent（Python或Golang编写），如下图：

![](https://raw.githubusercontent.com/zxwing/wiki/master/zstack/ZStack%E5%9F%BA%E4%BA%8E%E6%A8%A1%E6%8B%9F%E5%99%A8%E7%9A%84Integration-Test%E6%A1%86%E6%9E%B6/agent.png)

在Integreation Test中，我们用模拟器（通过内嵌的Jetty Server）实现所有Agent HTTP RPC接口，每个用例的JVM进程就是一个自包含的ZStack环境，如图：

![](https://raw.githubusercontent.com/zxwing/wiki/master/zstack/ZStack%E5%9F%BA%E4%BA%8E%E6%A8%A1%E6%8B%9F%E5%99%A8%E7%9A%84Integration-Test%E6%A1%86%E6%9E%B6/simulator.png)

## 实例

先看一个实际[例子](https://github.com/zstackio/zstack/blob/master/test/src/test/groovy/org/zstack/test/integration/kvm/lifecycle/OneVmBasicLifeCycleCase.groovy)：

```groovy
package org.zstack.test.integration.kvm.lifecycle

import org.springframework.http.HttpEntity
import org.zstack.header.vm.VmInstanceState
import org.zstack.header.vm.VmInstanceVO
import org.zstack.kvm.KVMAgentCommands
import org.zstack.kvm.KVMConstant
import org.zstack.sdk.VmInstanceInventory
import org.zstack.test.integration.kvm.OneVmBasicEnv
import org.zstack.testlib.EnvSpec
import org.zstack.testlib.SubCase
import org.zstack.testlib.VmSpec
import org.zstack.utils.gson.JSONObjectUtil

class OneVmBasicLifeCycleCase extends SubCase {
    EnvSpec env

    def DOC = """
test a VM's start/stop/reboot/destroy/recover operations 
"""

    @Override
    void setup() {
        spring {
            sftpBackupStorage()
            localStorage()
            virtualRouter()
            securityGroup()
            kvm()
        }
    }

    @Override
    void environment() {
        env = OneVmBasicEnv.env()
    }

    @Override
    void test() {
        env.create {
            testStopVm()
            testStartVm()
            testRebootVm()
            testDestroyVm()
            testRecoverVm()
        }
    }

    void testRecoverVm() {
        VmSpec spec = env.specByName("vm")

        VmInstanceInventory inv = recoverVmInstance {
            uuid = spec.inventory.uuid
        }

        assert inv.state == VmInstanceState.Stopped.toString()

        // confirm the vm can start after being recovered
        testStartVm()
    }

    void testDestroyVm() {
        VmSpec spec = env.specByName("vm")

        KVMAgentCommands.DestroyVmCmd cmd = null

        env.afterSimulator(KVMConstant.KVM_DESTROY_VM_PATH) { rsp, HttpEntity<String> e ->
            cmd = JSONObjectUtil.toObject(e.body, KVMAgentCommands.DestroyVmCmd.class)
            return rsp
        }

        destroyVmInstance {
            uuid = spec.inventory.uuid
        }

        assert cmd != null
        assert cmd.uuid == spec.inventory.uuid
        VmInstanceVO vmvo = dbFindByUuid(cmd.uuid, VmInstanceVO.class)
        assert vmvo.state == VmInstanceState.Destroyed
    }

    void testRebootVm() {
        // reboot = stop + start
        VmSpec spec = env.specByName("vm")

        KVMAgentCommands.StartVmCmd startCmd = null
        KVMAgentCommands.StopVmCmd stopCmd = null

        env.afterSimulator(KVMConstant.KVM_STOP_VM_PATH) { rsp, HttpEntity<String> e ->
            stopCmd = JSONObjectUtil.toObject(e.body, KVMAgentCommands.StopVmCmd.class)
            return rsp
        }

        env.afterSimulator(KVMConstant.KVM_START_VM_PATH) { rsp, HttpEntity<String> e ->
            startCmd = JSONObjectUtil.toObject(e.body, KVMAgentCommands.StartVmCmd.class)
            return rsp
        }

        VmInstanceInventory inv = rebootVmInstance {
            uuid = spec.inventory.uuid
        }

        assert startCmd != null
        assert startCmd.vmInstanceUuid == spec.inventory.uuid
        assert stopCmd != null
        assert stopCmd.uuid == spec.inventory.uuid
        assert inv.state == VmInstanceState.Running.toString()
    }

    void testStartVm() {
        VmSpec spec = env.specByName("vm")

        KVMAgentCommands.StartVmCmd cmd = null

        env.afterSimulator(KVMConstant.KVM_START_VM_PATH) { rsp, HttpEntity<String> e ->
            cmd = JSONObjectUtil.toObject(e.body, KVMAgentCommands.StartVmCmd.class)
            return rsp
        }

        VmInstanceInventory inv = startVmInstance {
            uuid = spec.inventory.uuid
        }

        assert cmd != null
        assert cmd.vmInstanceUuid == spec.inventory.uuid
        assert inv.state == VmInstanceState.Running.toString()

        VmInstanceVO vmvo = dbFindByUuid(cmd.vmInstanceUuid, VmInstanceVO.class)
        assert vmvo.state == VmInstanceState.Running
        assert cmd.vmInternalId == vmvo.internalId
        assert cmd.vmName == vmvo.name
        assert cmd.memory == vmvo.memorySize
        assert cmd.cpuNum == vmvo.cpuNum
        //TODO: test socketNum, cpuOnSocket
        assert cmd.rootVolume.installPath == vmvo.rootVolumes.installPath
        assert cmd.useVirtio
        vmvo.vmNics.each { nic ->
            KVMAgentCommands.NicTO to = cmd.nics.find { nic.mac == it.mac }
            assert to != null: "unable to find the nic[mac:${nic.mac}]"
            assert to.deviceId == nic.deviceId
            assert to.useVirtio
            assert to.nicInternalName == nic.internalName
        }
    }

    void testStopVm() {
        VmSpec spec = env.specByName("vm")

        KVMAgentCommands.StopVmCmd cmd = null

        env.afterSimulator(KVMConstant.KVM_STOP_VM_PATH) { rsp, HttpEntity<String> e ->
            cmd = JSONObjectUtil.toObject(e.body, KVMAgentCommands.StopVmCmd.class)
            return rsp
        }

        VmInstanceInventory inv = stopVmInstance {
            uuid = spec.inventory.uuid
        }

        assert inv.state == VmInstanceState.Stopped.toString()

        assert cmd != null
        assert cmd.uuid == spec.inventory.uuid

        def vmvo = dbFindByUuid(cmd.uuid, VmInstanceVO.class)
        assert vmvo.state == VmInstanceState.Stopped
    }

    @Override
    void clean() {
        env.delete()
    }
}

```

ZStack的Integreation Test使用groovy编写，通过JUnit运行。运行如下命令可以执行该case：

```shell
cd /root/zstack/test
mvn test -Dtest=OneVmBasicLifeCycleCase
```

## 依赖环境

在运行任何Integration Test，开发者的开发环境需要满足如下条件：

1. 从github上获得一份ZStack源代码
2. 系统中安装了Mariadb数据库（或mysql）并运行，且**数据库root用户的密码为空**

   > Integreation Test启动时会部署ZStack数据库，需要使用到数据库root用户，默认使用空密码，此项可以通过配置文件改变
3. 系统中已安装了rabbitmq并运行，**rabbitmq的guest用户使用默认密码**

我们强烈建议开发者使用一个干净的CentOS作为开发环境，**不要**把Integration Test和运行ZStack的试验环境放在同一台机器，Integration Test运行时部署数据库的操作会导致试验环境的ZStack数据库丢失。


## 编写测试用例

### 构成

所有Integreation Test（除后文讲到的Test Suite）都继承`SubCase`类，例如：

```groovy
class OneVmBasicLifeCycleCase extends SubCase {
```

并实现4个抽象函数：

1. setup：配置用例，主要用于加载运行用例需要用到的ZStack服务和组件
2. environment： 构造测试环境，例如创建zone、cluster，添加host等操作
3. test：执行具体测试代码
4. clean：清理环境 （仅当该case在test suite中运行时执行，后文详述）

测试用例运行时，上述4个函数依次执行，任何一个环节出现错误则测试终止退出（case在test suite中运行时例外）。

### 配置测试用例： setup()

ZStack采用Spring框架，通过XML文件配置和管理要加载的服务和组件。XML配置文件存在于两个目录：

1. [conf](https://github.com/zstackio/zstack/tree/master/conf/springConfigXml): 包含所有ZStack组件的XML配置文件
2. [test/src/test/resources/springConfigXml](https://github.com/zstackio/zstack/tree/master/test/src/test/resources/springConfigXml)：包含测试用例自有的XML配置文件（例如有的测试用例可能增加自己组件或服务），以及用于覆盖默认组件的的XML配置文件（例如[test/src/test/resources/springConfigXml/Kvm.xml](https://github.com/zstackio/zstack/blob/master/test/src/test/resources/springConfigXml/Kvm.xml)）在测试时就会覆盖默认的[conf/springConfigXml/Kvm.xml](https://github.com/zstackio/zstack/blob/master/conf/springConfigXml/Kvm.xml)

    >开发者可以使用覆盖默认组件的XML配置文件实现测试时改变默认组件的加载行为

在`setup()`函数中，我们需要指定该测试用例需要加载哪些组件的XML配置文件，这通过`spring`函数的DSL语法实现，例如：

```groovy
    @Override
    void setup() {
        spring {
            sftpBackupStorage()
            localStorage()
            virtualRouter()
            securityGroup()
            kvm()
        }
    }
```

>这里使用的DSL是典型的[groovy builder pattern](https://www.tutorialspoint.com/groovy/groovy_builders.htm)，在整个Integreation Test框架中我们大量使用了该DSL pattern。

在`spring`函数后的`{}` body中，开发者可以通过`include()`函数指定要加载的XML文件，例如：

```groovy
    @Override
    void setup() {
        spring {
            include("Kvm.xml") //指定XML文件名即可，不需要加路径
            include("eip.xml")
        }
    }
```

或者使用spring DSL内置的函数直接加载相关XML文件，例如`kvm()`就等同于`include("Kvm.xml")`。目前spring DSL提供如下默认内置函数：

| 函数名       | 描述           |
| ------------- |-------------|
| includeAll|加载系统中所有组件| 
| includeCoreServices|加载系统核心服务|
| nfsPrimaryStorage|加载NFS主存储服务|
|localStorage|加载本地主存储服务|
|vyos|加载vyos云路由服务|
|virtualRouter|加载虚拟路由服务|
|sftpBackupStorage|加载sftp备份存储服务|
|eip|加载eip服务|
|lb|加载负载均衡服务|
|portForwarding|加载端口转发服务|
|kvm|加载kvm服务|
|ceph|加载ceph主存储/备份存储服务|
|smp|加载sharedMountPoint主存储服务|
|securityGroup|加载安全组服务|

其中`includeAll`不应该被直接使用，开发者应该只加载测试用例使用的组件和服务。`includeCoreServices`会被spring DSL默认调用，例如：

```groovy
    @Override
    void setup() {
        spring {
            // 虽然没有指定任何XML，spring DSL仍然会为我们加载核心服务
        }
    }
```

会默认加载ZStack核心服务。

核心服务是指运行一个最小可用ZStack环境所需要的组件，[SpringSpec.groovy](https://github.com/zstackio/zstack/blob/0e2b956be2058a0971d52a61763d789948a89169/testlib/src/main/java/org/zstack/testlib/SpringSpec.groovy)包含了核心服务定义：

```groovy
    List<String> CORE_SERVICES = [
            "HostManager.xml",
            "ZoneManager.xml",
            "ClusterManager.xml",
            "PrimaryStorageManager.xml",
            "BackupStorageManager.xml",
            "ImageManager.xml",
            "HostAllocatorManager.xml",
            "ConfigurationManager.xml",
            "VolumeManager.xml",
            "NetworkManager.xml",
            "VmInstanceManager.xml",
            "AccountManager.xml",
            "NetworkService.xml",
            "volumeSnapshot.xml",
            "tag.xml",
    ]
```

> 核心服务是指 提供一个基础IaaS环境所需要的服务，并非指启动ZStack进程所需要的服务。例如我们完全可以启动一个不包含VmInstanceManager.xml（虚拟机服务）的ZStack进程，它仍然工作，例如可以提供物理机相关的API，但不能提供虚拟机相关API（因为虚拟机服务没有加载）。

核心服务之间大多并不相互依赖，例如`ZoneManager.xml`并不依赖于`HostManager.xml`。当开发人员想细粒度的控制系统加载的服务，可以通过将`INCLUDE_CORE_SERVICES`变量设置成false以组织spring DSL自动加载核心服务，例如：

```groovy
    @Override
    void setup() {
        INCLUDE_CORE_SERVICES = false //当该变量设置成false后，后续的spring DSL不会自动加载核心服务

        spring {
            include("ZoneManager.xml") //这里我们只加载跟zone相关的服务
        }
    }
```

spring DSL提供的内置函数定义在[SpringSpec.groovy](https://github.com/zstackio/zstack/blob/0e2b956be2058a0971d52a61763d789948a89169/testlib/src/main/java/org/zstack/testlib/SpringSpec.groovy)中，开发人员可以直接查看。随着后续ZStack服务的增加，还会有新的内置函数加入。

### 构建用例环境：environment()

绝大部分Integreation Test需要构建测试环境，例如要测试停止虚拟机，首先需要一个已经创建好的虚拟机，而创建一个虚拟机又必须事先创建好物理机、主存储、镜像、网络等资源。为了将开发者从构建环境的重复劳动中解放出来，Integreation Test框架提供env DSL帮助自动创建环境，先看一个例子：

```groovy
    EnvSpec myenv

    @Override
    void environment() {
        myenv = env {
            zone {
                name = "zone"

                l2NoVlanNetwork {
                    name = "l2"
                    physicalInterface = "eth0"

                    l3Network {
                        name = "l3"

                        ip {
                            name = "ipr"
                            startIp = "10.223.110.10"
                            endIp = "10.223.110.20"
                            gateway = "10.223.110.1"
                            netmask = "255.255.255.0"
                        }
                    }
                }
            }
        }
    }
```

在这个例子中，我们通过env DSL描述了一个环境，里面包含zone、l2NoVlanNetwork、l3Network、ip共4个资源。这里`env()`函数是env DSL的入口，用于创建一个`EnvSpec`对象，开发者可以直接调用其`create()`方法部署整个环境：

```groovy
  @Override
  void test() {
     myenv.create()
  }
```

env DSL语法中每个资源可以包含三种成员：

1. 参数：用于创建该资源的参数，例如`name = "zone"`就指定了创建该zone的name参数
2. 子资源：例如l2NoVlanNetwork包含在zone中，它就是zone的一个子资源
3. 函数：通常用于引用其它资源或关联其它资源

当`create()`函数调用时，测试框架会遍历env DSL定义的资源树，并调用相应资源的SDK API进行创建，例如zone就会使用SDK中的[CreateZoneAction](https://github.com/zstackio/zstack/blob/master/sdk/src/main/java/org/zstack/sdk/CreateZoneAction.java)进行创建。所以env DSL实质是为不同资源在SDK中的Create Action的参数赋值。例如zone资源包含`name`和`description`两个参数就对应了CreateZoneAction的name和description参数。

当一个资源被包含在另一个资源的描述中时，被包含的资源称为子资源，例如上例中l2NoVlanNetwork是zone的子资源。`create()`方法在遍历资源树时，会先创建父资源，再创建子资源。

当一个资源的创建依赖于其它资源时，需要使用`useXXX()`函数通过被依赖资源的名称引用该资源。例如：

```groovy

                virtualRouterOffering {
                    name = "vr"
                    memory = SizeUnit.MEGABYTE.toByte(512)
                    cpu = 2
                    useManagementL3Network("pubL3")
                    usePublicL3Network("pubL3")
                    useImage("vr")
                    useAccount("xin")
                }
```

对于virtualRouterOffering资源，其SDK[CreateVirtualRouterOfferingAction](https://github.com/zstackio/zstack/blob/master/sdk/src/main/java/org/zstack/sdk/CreateVirtualRouterOfferingAction.java)需要指定`managementNetworkUuid`、`publicNetworkUuid`、`imageUuid`字段，我们用`useManagementL3Network`、`usePublicL3Network`、`useImage`去引用名为pubL3三层网络和名为vr的镜像，它们都是virtualRouterOffering的被依赖资源。`create()`函数遍历资源树时，会首先创建被依赖资源，例如这里会保证pubL3三层网络和vr镜像先于virtualRouterOffering之前创建，并且在创建virtualRouterOffering时自动为`managementNetworkUuid`、`publicNetworkUuid`、`imageUuid`字段赋上相应资源的UUID值。

某些资源（例如cluster、zone）也可以使用函数去关联其它资源，例如cluster可以加载primary storage和l2network，则需要使用`attachPrimaryStorage()`和`attachL2Network()`函数：

```groovy
                cluster {
                    name = "cluster"
                    hypervisorType = "KVM"

                    kvm {
                        name = "kvm"
                        managementIp = "localhost"
                        username = "root"
                        password = "password"
                        usedMem = 1000
                        totalCpu = 10
                    }

                    attachPrimaryStorage("nfs", "ceph-pri", "local", "smp")
                    attachL2Network("l2")
                }
```




```
└── env
    ├── account
    │   ├── (field required) name
    │   └── (field required) password
    ├── cephBackupStorage
    │   ├── (field optional) availableCapacity
    │   ├── (field optional) description
    │   ├── (field optional) totalCapacity
    │   ├── (field required) fsid
    │   ├── (field required) monUrls
    │   ├── (field required) name
    │   └── (field required) url
    ├── diskOffering
    │   ├── (field optional) allocatorStrategy
    │   ├── (field optional) description
    │   ├── (field required) diskSize
    │   ├── (field required) name
    │   └── (method) useAccount
    ├── instanceOffering
    │   ├── (field optional) allocatorStrategy
    │   ├── (field optional) cpu
    │   ├── (field optional) description
    │   ├── (field optional) memory
    │   ├── (field required) name
    │   └── (method) useAccount
    ├── sftpBackupStorage
    │   ├── (field optional) availableCapacity
    │   ├── (field optional) description
    │   ├── (field optional) totalCapacity
    │   ├── (field required) name
    │   └── (field required) url
    ├── vm
    │   ├── (field optional) description
    │   ├── (field required) name
    │   ├── (method) useAccount
    │   ├── (method) useCluster
    │   ├── (method) useDefaultL3Network
    │   ├── (method) useDiskOfferings
    │   ├── (method) useHost
    │   ├── (method) useImage
    │   ├── (method) useInstanceOffering
    │   ├── (method) useL3Networks
    │   └── (method) useRootDiskOffering
    └── zone
        ├── (field optional) description
        ├── (field required) name
        ├── cephPrimaryStorage
        │   ├── (field optional) availableCapacity
        │   ├── (field optional) description
        │   ├── (field optional) totalCapacity
        │   ├── (field required) fsid
        │   ├── (field required) monUrls
        │   ├── (field required) name
        │   └── (field required) url
        ├── cluster
        │   ├── (field optional) description
        │   ├── (field required) hypervisorType
        │   ├── (field required) name
        │   └── kvm
        │       ├── (field optional) description
        │       ├── (field optional) managementIp
        │       ├── (field optional) totalCpu
        │       ├── (field optional) totalMem
        │       ├── (field optional) usedCpu
        │       ├── (field optional) usedMem
        │       ├── (field required) name
        │       ├── (field required) password
        │       └── (field required) username
        ├── eip
        │   ├── (field optional) description
        │   ├── (field optional) requiredIp
        │   ├── (field required) name
        │   ├── (method) useAccount
        │   ├── (method) useVip
        │   └── (method) useVmNic
        ├── l2NoVlanNetwork
        │   ├── (field optional) description
        │   ├── (field required) name
        │   └── (field required) physicalInterface
        ├── l2VlanNetwork
        │   ├── (field optional) description
        │   ├── (field required) name
        │   ├── (field required) physicalInterface
        │   └── (field required) vlan
        ├── lb
        │   ├── (field optional) description
        │   ├── (field required) name
        │   ├── (method) useAccount
        │   ├── (method) useVip
        │   └── listener
        │       ├── (field optional) description
        │       ├── (field required) instancePort
        │       ├── (field required) loadBalancerPort
        │       ├── (field required) name
        │       ├── (field required) protocol
        │       └── (method) useAccount
        ├── localPrimaryStorage
        │   ├── (field optional) availableCapacity
        │   ├── (field optional) description
        │   ├── (field optional) totalCapacity
        │   ├── (field required) name
        │   └── (field required) url
        ├── nfsPrimaryStorage
        │   ├── (field optional) availableCapacity
        │   ├── (field optional) description
        │   ├── (field optional) totalCapacity
        │   ├── (field required) name
        │   └── (field required) url
        ├── portForwarding
        │   ├── (field optional) allowedCidr
        │   ├── (field optional) description
        │   ├── (field required) name
        │   ├── (field required) privatePortEnd
        │   ├── (field required) privatePortStart
        │   ├── (field required) protocolType
        │   ├── (field required) vipPortEnd
        │   ├── (field required) vipPortStart
        │   ├── (method) useAccount
        │   ├── (method) useVip
        │   └── (method) useVmNic
        ├── securityGroup
        │   ├── (field optional) description
        │   ├── (field required) name
        │   ├── (method) useAccount
        │   ├── (method) useL3Network
        │   ├── (method) useVmNic
        │   └── rule
        │       ├── (field optional) allowedCidr
        │       ├── (field required) endPort
        │       ├── (field required) protocol
        │       ├── (field required) startPort
        │       └── (field required) type
        ├── smpPrimaryStorage
        │   ├── (field optional) availableCapacity
        │   ├── (field optional) description
        │   ├── (field optional) totalCapacity
        │   ├── (field required) name
        │   └── (field required) url
        └── virtualRouterOffering
            ├── (field optional) allocatorStrategy
            ├── (field optional) cpu
            ├── (field optional) description
            ├── (field optional) isDefault
            ├── (field optional) memory
            ├── (field optional) publicL3Network
            ├── (field required) managementL3Network
            ├── (field required) name
            ├── (method) useAccount
            ├── (method) useImage
            ├── (method) useManagementL3Network
            └── (method) usePublicL3Network
```




# How to build a Kali Linux VM from scratch with Ansible

* [x] Vmware ESXi
* [x] vSphere
* [x] vCenter

Par do [ansible-vmware-ubuntu](https://github.com/helviojunior/ansible-vmware-ubuntu):
lá a instalação desatendida usa o **autoinstall** do Ubuntu Server (subiquity +
cloud-init NoCloud); aqui ela usa o **preseed** do debian-installer, porque a ISO
do Kali (`kali-linux-YYYY.N-installer-amd64.iso`) é um instalador Debian, não um
live-server subiquity — os dois formatos de seed são incompatíveis.

A ISO oficial é remasterizada a cada deploy: o `preseed.cfg` entra na raiz da ISO
e as configs de boot (`isolinux` p/ BIOS e `grub` p/ EFI) ganham
`auto=true priority=critical preseed/file=/cdrom/preseed.cfg` na linha do kernel —
sem esses parâmetros o instalador para nos prompts interativos.

## Installing

```bash
ansible-galaxy collection install community.vmware vmware.vmware
```

A `vmware.vmware` já vem como dependência da `community.vmware`, mas instalar as
duas explicitamente evita ficar sem ela quando a `community.vmware` já estava
instalada de antes (o `ansible-galaxy` pula o que já existe).

O `xorriso` é obrigatório (extrai e regrava a ISO):

```bash
apt-get install -y xorriso      # Debian/Ubuntu
brew install xorriso            # macOS
```

Instale o pyvmomi do meu fork, por causa de um fix da limitação de licença free do ESXi:

```bash
python3 -m pip install git+https://github.com/helviojunior/pyvmomi
```

## Executing

```bash
cp vars_sample.yml vars.yml && $EDITOR vars.yml

ip="10.10.10.10"; # Vmware server IP
ansible-playbook -i $ip, deploy_kali.yml -e @vars.yml
```

Numa estação limpa, acrescente `-e install_controller_deps=true` para instalar as
dependências python do controller (`jmespath`, `netaddr`, `requests`).

O IP da VM fica em `output/<vm_name>_ip.txt`.

## Variáveis

| Var | Descrição |
|-----|-----------|
| `vcenter_login` / `vcenter_password` | credenciais do ESXi/vCenter |
| `vcenter_datacenter` / `vcenter_datastore` | destino da VM (`ha-datacenter`/`datastore1` no ESXi standalone) |
| `vm_iso` / `vm_iso_url` | ISO *installer* do Kali. A ISO baixada fica em `iso_cache/` |
| `vm_iso_path` | ISO já resolvida por um cache externo — com ela o playbook não baixa nada |
| `vm_iso_sha256` | sha256 esperado da ISO; conferido no download e no reaproveitamento |
| `vm_name` | nome da VM no inventário do vCenter (o vm_manager usa `vm-<hex do deploy>`) |
| `vm_annotation` | descrição da VM no vCenter — é onde fica o nome legível |
| `vm_hostname` | hostname do sistema instalado |
| `vm_network` | portgroup |
| `vm_disk_gb` / `vm_memory_mb` / `vm_num_cpus` | dimensionamento |
| `vm_username` / `vm_password` | identidade criada pelo preseed |
| `vm_password_hash` | hash crypt(3)/SHA-512 da senha. Vazio = gerado de `vm_password` |
| `vm_ssh_public_key` | chave pública autorizada para `vm_username` **e root** |
| `vm_ssh_private_key_file` | opcional: liga o smoke test de SSH ao final |
| `disable_ipv6` | desliga o IPv6 no sistema instalado **e no kernel do instalador** (`ipv6.disable=1`), padrão `true` |
| `vm_use_network_mirror` | `false` (padrão) instala a base só do CD; `true` usa mirror de rede já no instalador |
| `vm_kali_mirror_host` / `_dir` / `_suite` | mirror gravado no `sources.list` (padrão: `kali.download` `/kali` `kali-rolling`) |
| `vm_apt_proxy` | proxy HTTP de saída para o apt (ex.: `http://10.255.0.1:3128`); vazio = sem proxy |
| `install_controller_deps` | `true` instala as deps python do controller |

> **"Bad archive mirror" no instalador:** por padrão a base é instalada **só do CD**
> (`vm_use_network_mirror: false`) — a ISO *installer* do Kali traz o pool completo
> (`openssh-server`, `open-vm-tools` etc.), então o instalador **não** precisa de rede.
> Isso evita a tela *Configure the package manager → Bad archive mirror*, que ocorre
> quando o redirector `http.kali.org` aponta para um mirror que a rede interna não
> alcança (visto no console virtual 4: `choose-mirror ... mirror does not support the
> specified release`). O `/etc/apt/sources.list` do sistema instalado é escrito pela
> CDN `kali.download` para a fase pós-boot (ansible). Se essa rede exigir proxy de
> saída, preencha `vm_apt_proxy`.

## O que a VM entrega

- usuário `vm_username` com a senha `vm_password` e **sudo sem senha**
  (`/etc/sudoers.d/90-vmmanager`);
- `vm_ssh_public_key` no `authorized_keys` do usuário e do root;
- `open-vm-tools` instalado e habilitado — é por ele que o vCenter reporta o IP
  do guest (atenção: o `hostName` é reportado via backdoor VMware mesmo **sem** rede;
  o `ipAddress` só aparece quando a interface pega IP);
- rede por DHCP via **`systemd-networkd`** (cliente DHCP embutido no systemd — não
  depende de pacote externo, que o Kali rolling já não traz, p.ex. `isc-dhcp-client`).
  O `late_command` grava `/etc/systemd/network/10-dhcp.network` casando `en*`/`eth*`
  (independe do nome da NIC). Sem isso, numa instalação offline o `netcfg` às vezes
  não deixa a interface configurada e o guest sobe sem IPv4;
- DNS via serviço `vmm-resolvconf` (oneshot no boot): como o `systemd-resolved` **não**
  vem na instalação mínima do Kali, esse serviço gera o `/etc/resolv.conf` a partir do
  **DNS que o DHCP entregou ao `systemd-networkd`** (lido de `/run/systemd/netif/links/*`).
  Funciona em qualquer rede — inclusive onde o DNS externo é bloqueado e só o resolver
  interno resolve. `vm_dns_primary`/`vm_dns_secondary` (default `1.1.1.1`/`8.8.8.8`) são
  só o **fallback**, usados quando o DHCP não informa DNS;
- base **headless e enxuta** (sem desktop nem metapacote de ferramentas): as
  ferramentas de pentest entram depois, pelos playbooks do template no vm_manager;
- IPv6 desligado por sysctl (`/etc/sysctl.d/99-disable-ipv6.conf`). `-e disable_ipv6=false` mantém o IPv6;
- `/var/lib/cloud/instance/boot-finished` — o Kali não traz cloud-init, então o
  `late_command` do preseed cria o marcador que o vm_manager (`Runner.wait_boot`)
  checa via SSH para dar a máquina como pronta.

## Como o deploy funciona

| Play | O que faz |
|------|-----------|
| 1 (`all`) | `tasks/base.yml` (checagens + deps do controller) e `tasks/seed.yml` (baixa a ISO, extrai, injeta o preseed, regrava a ISO desatendida) |
| 2 (`vSphere`) | `tasks/deploy.yml` — checa datacenter/datastore, sobe a ISO, cria a VM, liga, espera a instalação terminar, pega o IP e solta a mídia |
| 3 (`new_kali`) | smoke test por SSH (só quando `vm_ssh_private_key_file` é informado) |

Detalhes que valem a pena saber:

- **Boot order `disk, cdrom`**: no primeiro boot o disco está vazio (sem MBR) e a
  BIOS cai no CD; depois da instalação ela passa a bootar do disco sem depender
  de o instalador ejetar a mídia.
- **Fim da instalação**: o debian-installer **não** roda o `open-vm-tools`, então
  o guest só reporta um `hostName` depois que o sistema instalado sobe (com o
  open-vm-tools que o preseed instala). O playbook espera o guest reportar o
  `vm_hostname` — é o sinal de que a instalação terminou e a VM reiniciou.
- **Regravação da ISO**: as opções vêm do próprio xorriso
  (`-report_el_torito as_mkisofs` sobre a ISO original), o que preserva volume
  id, El Torito BIOS, partição EFI e system area.
- **BIOS x EFI**: a VM é criada com `boot_firmware: bios`, então o que arranca é o
  `isolinux`. O `seed.yml` injeta o preseed no isolinux **e** no grub (EFI) por
  segurança, caso a VM seja migrada para firmware EFI.
- **Nomes de arquivo**: derivam do slug do `vm_hostname` (`Teste 001` →
  `teste-001`), então espaço e acento no nome da VM não vazam para os comandos
  do xorriso nem para o caminho no datastore.
- **Cache da ISO original**: `iso_cache/` por padrão. Quando quem chama já tem um
  cache próprio (o vm_manager tem um global), basta passar `vm_iso_path` — o
  playbook usa e não baixa nada.

## Status / pontos a validar na primeira execução real

Este repo foi escrito espelhando o `ansible-vmware-ubuntu` e **ainda não foi
testado ponta a ponta** contra um ESXi. Pontos que podem precisar de ajuste fino
conforme a release do Kali:

- caminhos do kernel/initrd no instalador (`/install.amd/vmlinuz`,
  `/install.amd/initrd.gz`) e o nome do `isolinux.bin`/`boot.cat` no fallback do
  `xorriso -as mkisofs`;
- o espelho do preseed (`http.kali.org` / `kali-rolling`) e a seleção de pacotes
  (hoje: base enxuta, sem desktop/metapacote);
- `guest_id`: default `ubuntu64Guest` (família Debian, aceito amplamente). Os ids
  `debianXX_64Guest` variam por versão do ESXi e alguns hosts rejeitam com
  `configSpec.guestId` — sobrescreva com `vm_guest_id` se quiser outro id.

Use `-e keep_build_files=true` para manter `build/<slug>/` e inspecionar a ISO
remasterizada quando algo falhar.

## Common error

```
objc[7453]: +[__NSCFConstantString initialize] may have been in progress in another thread when fork() was called.
```

To solve this error run:

```bash
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES
```

## Inspiration
- [ansible-vmware-ubuntu](https://github.com/helviojunior/ansible-vmware-ubuntu)
- [ansible-vmware-windows](https://github.com/helviojunior/ansible-vmware-windows)
- [Debian preseed](https://www.debian.org/releases/stable/amd64/apb.html)

# Bashrc Example

Source: `~/.bashrc`

```bash
# ~/.bashrc
# -------------------------------------------------------------------------
# Clean, safe configuration for ROS 2 Humble + VS Code
# -------------------------------------------------------------------------
echo ">>> BASHRC LOADED <<<"

# If NOT running interactively, stop here
case $- in
    *i*) ;;       # interactive → continue
      *) return;; # non-interactive → STOP (important for VS Code ROS extension)
esac

# You may enable this for debugging, but keep it OFF normally
# echo "BASHRC Loading..."

###############################################################################
#                             INTERACTIVE-ONLY CODE                           #
###############################################################################

# History settings
HISTCONTROL=ignoreboth
shopt -s histappend
HISTSIZE=1000
HISTFILESIZE=2000
shopt -s checkwinsize

# Make less more friendly
[ -x /usr/bin/lesspipe ] && eval "$(SHELL=/bin/sh lesspipe)"

# Set debian chroot for prompt
if [ -z "${debian_chroot:-}" ] && [ -r /etc/debian_chroot ]; then
    debian_chroot=$(cat /etc/debian_chroot)
fi

# -------------------------------------------------------------------------
# PROMPT (clean – no virtualenv integration)
# -------------------------------------------------------------------------
case "$TERM" in
    xterm-color|*-256color) color_prompt=yes;;
esac

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
        color_prompt=yes
    else
        color_prompt=
    fi
fi

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

# xterm title
case "$TERM" in
xterm*|rxvt*)
    PS1="\[\e]0;\u@\h: \w\a\]$PS1"
    ;;
*)
    ;;
esac

# -------------------------------------------------------------------------
# General aliases
# -------------------------------------------------------------------------
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'
    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

# Load personal aliases
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

# Completion
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi
alias colbuild='colcon build --symlink-install && source ~/ROS_Deployment/install/setup.bash'

###############################################################################
#                              OPTIONAL ROS SETTINGS                           #
###############################################################################
# IMPORTANT:
# These MUST NOT be auto-sourced for VS Code ROS extension.
# You must source them manually in terminals:
#
#   source /opt/ros/humble/setup.bash
#   source ~/ROS_Project/install/setup.bash
#
###############################################################################

# Export recommended ROS env
# ROS2
source /opt/ros/humble/setup.bash

# Your workspace
source ~/ROS_Deployment/install/setup.bash

export ROS_DISABLE_SHM=1
export QT_QPA_PLATFORM=xcb

export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
# Optional: set FASTRTPS_DEFAULT_PROFILES_FILE only if the file exists (avoids XMLPARSER errors)
# export FASTRTPS_DEFAULT_PROFILES_FILE="$HOME/.config/fastrtps_no_shm.xml"
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH


export ETH_IFACE=enp58s0
export LIVOX_IP=192.168.1.5/24

rosboot() {
    echo "🔴 Killing ROS2 processes..."
    killall -9 ros2 2>/dev/null
    killall -9 rviz2 2>/dev/null
    killall -9 livox_ros_driver2_node 2>/dev/null

    echo "🧹 Clearing DDS shared memory..."
    sudo rm -rf /dev/shm/*

    echo "🔄 Re-sourcing environments..."
    source /opt/ros/humble/setup.bash
    source ~/livox_ws/install/setup.bash
    source ~/ROS_Deployment/install/setup.bash

    # Match remote ROS 2 node on the network (same DDS domain + not localhost-only)
    export ROS_DOMAIN_ID=10
    export ROS_LOCALHOST_ONLY=0

    echo "🚀 Ready to relaunch (ROS_DOMAIN_ID=10, network discovery on)"
}
net_mode(){
   sudo ip addr flush dev $ETH_IFACE
   sudo ip addr add $LIVOX_IP dev $ETH_IFACE
   sudo ip link set $ETH_IFACE up 
   ip a show $ETH_IFACE

}
launch_sensors(){
   cd ~/ROS_Robot_Humble
   net_mode
   ros2_clear
   docker compose -f docker/docker-compose.yml up --build


 }

lidar_mode(){
   sudo ip addr flush dev $ETH_IFACE
   sudo dhclient $ETH_IFACE
   ip a show $ETH_IFACE
}
alias livox_start="~/start_livox_system.sh"

# Jetson / TX2i (or other host on robot LAN)
txconnect() {
  local iface cidr my_ip gateway target

  iface="$(ip route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="dev"){print $(i+1); exit}}')"
  if [ -z "$iface" ]; then
    echo "txconnect: could not detect active network interface"
    return 1
  fi

  cidr="$(ip -4 -o addr show dev "$iface" | awk '{print $4; exit}')"
  my_ip="$(ip -4 -o addr show dev "$iface" | awk '{print $4}' | cut -d/ -f1 | head -n1)"
  gateway="$(ip route | awk -v ifc="$iface" '$1=="default" && $5==ifc {print $3; exit}')"

  if [ -z "$cidr" ]; then
    echo "txconnect: no IPv4 address found on $iface"
    return 1
  fi

  if ! command -v nmap >/dev/null 2>&1; then
    echo "txconnect: nmap is required for auto-discovery (sudo apt install nmap)"
    return 1
  fi

  target="$(
    nmap -p 22 --open "$cidr" -oG - 2>/dev/null \
      | awk '/22\/open/{print $2}' \
      | awk -v me="$my_ip" -v gw="$gateway" '$1!=me && $1!=gw {print; exit}'
  )"

  if [ -z "$target" ]; then
    echo "txconnect: no SSH host found on $cidr (iface: $iface)"
    return 1
  fi

  echo "txconnect: connecting to ubuntu@$target"
  ssh "$@" "ubuntu@$target"
}
export ROS_DOMAIN_ID=10
export ROS_LOCALHOST_ONLY=0
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

# Handy when matching robot publishers that use RELIABLE QoS (e.g. Microstrain /imu/data)
alias imu_echo='ros2 topic echo /imu/data --qos-reliability reliable'
```

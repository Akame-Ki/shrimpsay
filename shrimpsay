#!/usr/bin/env bash
text=${1:-Hello i like oxygen!}
padding=2

cyan=$'\033[36m'
orange=$'\033[38;5;208m'
reset=$'\033[0m'

text_width=${#text}
bubble_width=$((text_width + padding * 2))
border=$(printf '%*s' "$bubble_width" '' | tr ' ' '-')

printf '%s        .%s.%s\n' "$cyan" "$border" "$reset"
printf '%s       (  %s  )%s\n' "$cyan" "$text" "$reset"
printf '%s        .%s.%s\n' "$cyan" "$border" "$reset"

printf '%s' "$orange"
cat <<'EOF'           
⠀⠀⠀⠀⠘⠒⠖⠲⠒⠖⠲⠒⠖⠲⠒⠖⠲⢤⣀⠀ /
⠀⠀⠀⣀⣴⠦⠠⣤⠤⠤⠤⠤⠤⠤⠤⠤⠤⣤⠈⣆/
⠀⣰⡾⠋⠀⠀⠀⣻⠀⠀⠀⠀⣖⣳⠀⠀⠀⣽⠀⣸
⣰⠏⠖⣀⠀⠀⠀⣯⠀⠀⠀⠀⠀⠀⠀⠀⣰⢃⡴⠃
⡇⠀⠀⠈⣳⣄⢀⡽⢤⡤⢤⡤⣤⠤⠔⠚⠉⠁⠀⠀
⢭⣀⣀⡀⢠⠎⠛⠀⠀⠀⡎⠱⡌⢢⠀⠀⠀⠀⠀⠀
⣽⠀⠀⠀⣇⠀⠀⠀⠀⠀⠇⠀⠇⠸⠀⠀⠀⠀⠀⠀
⢻⣦⡠⠐⣇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠈⠳⣎⠙⠢⣄⠀⠀⢀⣤⠴⡶⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠈⠓⠶⠤⣉⣹⣁⣀⣋⣧⠀⠀⠀⠀⠀⠀⠀
EOF
# shrimp ascii art is form emojicombos.com/shrimp-ascii-art
printf '%s' "$reset"


pkgname=hyprland-workspace-cycler
pkgver=1.0.0
pkgrel=1
pkgdesc="Cycle through non-empty workspaces in Hyprland"
arch=('x86_64')
url="https://github.com/SaimonDahal-02/hyprcyclr"
license=('MIT')
depends=('hyprland' 'jq')
source=("cycle_next.sh" "cycle_prev.sh" "README.md")
sha256sums=('40dc73c66aaad47584790653c73e9311882413fe40ea90ca5a66090ec107db03' '6f37ef548f8d1b262e7f6f83161ab779f62b25e45177bc6a8ebf135c5cfadb2b' 'b5fa586f7b0a01e8b6dc3b7def692182811783c8abad4e0790acce1e94d83a48') 

package() {
    # Install scripts
    install -Dm755 cycle_next.sh "$pkgdir/usr/bin/cycle_next"
    install -Dm755 cycle_prev.sh "$pkgdir/usr/bin/cycle_prev"
    
    # Install documentation
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
}

post_install() {
    echo "======================================================"
    echo "Example binds to your hyprland.conf to cycle through the non-empty workspaces:"
    echo "bind = $mainMod, TAB, exec, cycle_next"
    echo "bind = $mainMod SHIFT, TAB, exec, cycle_prev"
    echo "======================================================"
}

use this inbetween
@Listener
public void kill (Death death){
    if (death.getCause().first(Player.class).isPresent()){
        
    }
}
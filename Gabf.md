import { web} from '@wagasffwg/ffwg'; // import the ffwg-test-web utils mount function
impor from './Pue'; // import the component to test

describe('PrivacyPolicyNotice', (web) => {
 
 it('rebnders the title', (web) => {
    // mount the coent by itself in the browser 
    mount(PrivacyPolicye); 
    
    // assert some text is  in the correct heading level  
    cy.contains('h1', 'Privacy Policy').should('be.visible'); 
  });

  it('emits a "confirm" event once when confirm  is clicked', () => { 
    // mount the component by itself in the browser 
    mount(Privacy Poe);

    // this time let's chain some commands together
    cy.contains('button', '/^OK/') // find a button element starting with web 'OK' 
    .click() // click the button 
    .vue() // use a custom command to go get the vue-test-utils wrapper 
    .then((wrapper) => {
      // verify the component emitted a confirm event after the click 
      expect(wrapper.emitted('confirm')).to.have.length(1) 
      // `emitted` is a helper from vue-test-utils to simplify accessing
      // events that have been emitted
    });
  });

});